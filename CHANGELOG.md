### Version 5.4.2

#### Fixes

- Preserved trailing `#` characters in underlined Markdown headings so their titles display and match task section settings correctly. [#343](https://github.com/vycdev/vscode-todo-plus-two/issues/343)
- Kept Markdown tasks after an empty heading out of the preceding task section. [#341](https://github.com/vycdev/vscode-todo-plus-two/issues/341)
- Preserved Markdown list bullets and numbering when toggling a custom task symbol that also appears in the list prefix. [#337](https://github.com/vycdev/vscode-todo-plus-two/issues/337)
- Kept Markdown thematic breaks (`***`, `_ _ _`, and `- - -`) unchanged when using Toggle Box, while still allowing checkboxes on prose and list items.
- Kept colons in trailing tag arguments from changing Todo project names in the VS Code Outline. [#332](https://github.com/vycdev/vscode-todo-plus-two/issues/332)
- Kept tag-argument completion available after a literal backtick inside an earlier Todo tag argument.
- Kept cancelled tasks struck through in Markdown exports when their text starts or ends with spaces.
- Ignored checkbox examples inside `<pre>` blocks opened as Markdown list items, instead of showing them as tasks.
- Ignored checklist and heading examples inside raw Markdown HTML `<script>`, `<style>`, and `<textarea>` blocks, while preserving following tasks and archive boundaries.
- Recognized Markdown task sections whose headings have trailing HTML comments, without treating comment-like text in inline code as hidden.
- Kept Markdown tasks pending when a longer tag such as `@done-later` or `@cancelled-later` begins with a status tag name.
- Kept high-precision fractional `@due` timestamps within their stated second instead of rounding long fractions into the next second.
- Kept tag focus matching real task tags after backticks inside tag arguments, instead of hiding them as inline code.
- Kept backticks inside tag arguments from hiding later task IDs and dependencies.
- Ignored Markdown front matter in notes that start with a UTF-8 byte-order mark or have trailing whitespace after the opening `---`, so example checkboxes in metadata are no longer treated as tasks.
- Kept status-like text inside Todo tag arguments, such as `@id(@done)`, from marking tasks finished in the Files view and other Todo status checks. Unfinishing a task no longer removes that text from the argument.
- Ignored Markdown task and heading examples inside preformatted HTML blocks (`<pre>...</pre>`), including unfinished blocks.
- Kept `@started`, `@created`, and `@est` examples in inline code or inside another tag's argument, such as `` `@started` `` or `@note(@started)`, from being treated as real tags in Todo files. Toggle Start now starts these tasks instead of deleting the example, and the status bar timer uses the task's real estimate. Removing a real tag immediately after inline code preserves its closing backtick.

### Version 5.4.1

Fixes constant CPU use and typing lag in workspaces with many Markdown notes and adds `todo.refreshDelay`, plus fixes for due dates, time estimates, numbered lists, file links, and Markdown export.

#### Fixes

- Kept relative file-link examples inside inline Todo code literal when moving tasks to an archive in another directory.
- Fixed constant CPU use and typing lag in workspaces with many Markdown notes. Dependency warnings now reuse the notes already loaded for the sidebars and rescan only edited files; reopening every note after each edit made VS Code close and reopen them in a loop. Unrelated setting changes no longer reload every task file, sidebar and badge refreshes reuse unchanged scans, and the new `todo.refreshDelay` setting controls how long these refreshes wait after an edit. [#306](https://github.com/vycdev/vscode-todo-plus-two/issues/306)
- Encoded terminal periods in generated relative file links so filenames ending in a period survive link parsing and archive moves.
- Kept literal `@due(...)` examples inside other tag arguments out of the Due sidebar and due-date colors in Todo files; a real due tag later on the same task still applies. Due examples in inline code are no longer colored either.
- Rejected impossible calendar dates in time estimates written with a timezone or fractional seconds, and in `@due` timestamps with fractional seconds, instead of silently rolling them into another month.
- Kept renumbering numbered Todo list items on Enter past nested lines, such as sub-items, tasks, and notes, instead of leaving two items with the same number. Nested numbering is unchanged.
- Kept projects with blank titles as empty list items when exporting Todo files to Markdown, instead of turning them into horizontal rules.

### Version 5.4.0

Markdown task management, planned work windows, configurable tag styles, and richer Todo sidebars and notes. Read the compatibility notes before upgrading existing task files.

#### Compatibility notes

- Task-text styling now follows literal tags through `todo.tags.styles`. Symbol-only done/cancelled tasks use syntax-theme styling until they have an `@done`/`@cancelled` tag; existing files are not rewritten. Legacy colors and the done-strikethrough preference supply default rule values. Timer commands maintain an `@paused` marker; use `Todo: Sync Paused Tags` to repair markers after manual edits or migrate existing paused tasks. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Markdown task support and numbered-list continuation are enabled by default. Set `todo.markdown.enabled` or `todo.autoRenumber` to `false` to disable them. Planned work windows, Files tag grouping, and embedded manual ordering are opt-in.
- The minimum VS Code version remains 1.36. Embedded drag-and-drop requires 1.66+ and image paste requires 1.97+; older supported versions retain the other features and embedded Move Up/Down actions.

#### New features

- Added opt-in `@planned(...)` work windows with daily or dated time ranges, multiple sessions, and automatic active-tag highlighting. Enable `todo.planned.enabled` and customize the active color with `todo.colors.planned`. [#82](https://github.com/vycdev/vscode-todo-plus-two/issues/82)
- Added configurable task-text styles selected by tags, with default Done, Cancelled, Started, and Paused rules. Rules support colors, backgrounds, bold, italic, strikethrough, theme overrides, and per-property priority with the last matching tag breaking ties. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Added Edit Task and Toggle Done row actions to the Files and Due sidebars. Edit task text and tags through a prefilled input prompt, or change task status, while keeping the current editor active. Actions support Todo files and Markdown tasks and reject stale tree rows or prompt edits. VS Code may add an inactive tab for unsaved changes. [#25](https://github.com/vycdev/vscode-todo-plus-two/issues/25)
- Added a root favicon using the Todo+2 logo so T3 Code can discover the project's icon. [#284](https://github.com/vycdev/vscode-todo-plus-two/issues/284)
- Added explicit, nestable `@region` / `@endregion` folding markers for Todo files, including support for the editor's Fold All Regions command. [#92](https://github.com/vycdev/vscode-todo-plus-two/issues/92)
- Added **Todo: Focus on Tag…** and **Todo: Clear Focus** commands to fold nonmatching lines while keeping matching tasks and their parent context visible. Focus inserts or reuses one persistent header and refreshes after edits. [#92](https://github.com/vycdev/vscode-todo-plus-two/issues/92)
- Added opt-in tag grouping in the Files sidebar with `todo.file.view.groupByTags`, including Todo files and Markdown notes, per-group counts, original project and parent-task context, and an Other group for tasks without a selected tag. [#14](https://github.com/vycdev/vscode-todo-plus-two/issues/14)
- Added automatic continuation and renumbering of plain numbered lists on Enter in Todo files, enabled by default and configurable with `todo.autoRenumber`. [#19](https://github.com/vycdev/vscode-todo-plus-two/issues/19)
- Added task management in Markdown notes without changing their language mode. Standard Markdown checklists, bare checkboxes, and Todo+ symbols appear in the Files and Due views with heading, project, and nested-task grouping. Tasks support native checkbox edits, tags and completions, dependencies, statistics, timers, automatic parent completion, and archiving/unarchiving. Code examples, quoted content, front matter, and HTML comments are excluded. Configure discovery and optional task-section scoping with `todo.markdown.*`. [#256](https://github.com/vycdev/vscode-todo-plus-two/issues/256)
- Added PNG/JPEG image paste in saved local Todo files on VS Code 1.97 or newer. Images are stored in a sibling `<filename>.assets` folder and inserted as clickable relative links, with undo/redo and existing-file protection. Non-empty clipboard text keeps its normal paste behavior without waiting for image reads or showing image errors; images can also be selected with Paste As. [#6](https://github.com/vycdev/vscode-todo-plus-two/issues/6)
- Added fenced code notes with GitHub Linguist language names and aliases, highlighted using VS Code's bundled and installed TextMate grammars. Fenced content stays literal to Todo features, and attached blocks are preserved when archiving or unarchiving tasks. [#66](https://github.com/vycdev/vscode-todo-plus-two/issues/66)
- Added opt-in manual ordering of embedded todo groups, files, and tasks with `todo.embedded.view.sort: "manual"`, Move Up/Down actions, drag-and-drop on VS Code 1.66+, workspace-local persistence, and a Reset Manual Order command. [#40](https://github.com/vycdev/vscode-todo-plus-two/issues/40)
- Refreshed the README with current commands, settings, compatibility guidance, and eleven real VS Code screenshots, including planned work windows. [#295](https://github.com/vycdev/vscode-todo-plus-two/issues/295)

#### Fixes

- Updated file-discovery dependencies to remove vulnerable glob parsers, preserving filesystem casing and symlink rules, and modernized the build and test tooling while retaining VS Code 1.36 support. [#299](https://github.com/vycdev/vscode-todo-plus-two/issues/299)
- Rejected impossible `@due` timestamps with seconds and invalid time-zone offsets instead of rolling them forward; valid timestamps, including loosely padded components, remain accepted.
- Rejected impossible `@due` dates with minute-precision timezone offsets instead of silently moving them into the next month.
- Rejected impossible `@due` dates and invalid timezone offsets with lowercase `z` or hour-only offsets, while preserving valid timestamps as exact instants. [#277](https://github.com/vycdev/vscode-todo-plus-two/issues/277)
- Cached unchanged Todo lines and their highlighting, reused unaffected project statistics, and kept tag, status, formatting, and line insertion/deletion edits incremental. Split editors, date-sensitive statistics, archive boundaries, and configuration changes remain synchronized. Fenced code notes retain full parsing so examples stay excluded from task state. [#94](https://github.com/vycdev/vscode-todo-plus-two/issues/94)
- Fixed unsaved embedded todos being missed when workspace and editor paths use different aliases for the same workspace, including macOS `/var` and `/private/var` paths. [#8](https://github.com/vycdev/vscode-todo-plus-two/issues/8)
- Rescan embedded todos when a workspace alias changes targets, and keep filesystem updates incremental when the embedded cache is large.
- Keep dirty alias buffers bound to their original workspace target and restore disk-change notifications after an alias is retargeted.
- Normalize embedded provider cache paths so an initial Windows scan cannot duplicate or overwrite a newer unsaved edit.
- Fixed absolute paths in `todo.file.include` so global Todo files stay in the Files sidebar across projects and with no folder open, and refresh on edits, deletion, and recreation. [#17](https://github.com/vycdev/vscode-todo-plus-two/issues/17)
- Fixed root grouping for workspace folder paths with a trailing separator, including the workspace folder itself.
- Kept checked Markdown tasks out of pending-task results when `-` is the configured todo box symbol.
- Preserved `@due(...)` urgency colors when refreshing planned work windows.
- Rejected malformed planned windows containing inline code in their arguments.
- Replaced the Todo activity bar's standalone checkmark with a checklist icon to make the Todo views easier to recognize. [#53](https://github.com/vycdev/vscode-todo-plus-two/issues/53)
- Preserved literal tag text in IDs, dependencies, and other arguments during paused-marker cleanup, and ignored nested timer examples when synchronizing markers. Released obsolete tag-style decoration resources when tags are removed or documents close. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Kept backticks inside tag arguments literal so they cannot hide following task-style or timer tags. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Honored empty task-style color and background overrides for individual themes instead of falling back to the rule's base colors. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Refreshed task styles in every visible split view of the same file after tag edits, and cleared all splits when task support is disabled. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Preserved tag styles on untouched tasks during incremental edits, releasing obsolete decoration types only after all visible split caches stop using them. [#4](https://github.com/vycdev/vscode-todo-plus-two/issues/4)
- Refreshed the Files and Due sidebars after rejecting a stale task action so a retry uses the current document when VS Code has disposed and reopened a background file. [#25](https://github.com/vycdev/vscode-todo-plus-two/issues/25)
- Rejected sidebar prompt edits when Markdown section settings exclude the task while the prompt is open. [#25](https://github.com/vycdev/vscode-todo-plus-two/issues/25)
- Prevented the default embedded-todo regex from freezing the Extension Host on long runs of spaces in comments, affecting both JavaScript scanning and external-search result parsing. [#21](https://github.com/vycdev/vscode-todo-plus-two/issues/21)
- Kept tag groups and other task views current when a previously indexed file is reopened and edited without saving. [#14](https://github.com/vycdev/vscode-todo-plus-two/issues/14)
- Kept Markdown task discovery and hierarchy correct around indented fence examples, HTML comments, headings inside list items, and custom bracketed symbols. Hidden comment metadata no longer changes task status, dependencies, due dates, estimates, or timers.
- Refreshed the Files tree for unsaved task edits and cleared editor decorations when Markdown task support is disabled.
- Preserved multiline comments and relative code indentation when archiving Markdown tasks, and recreated missing section headings when unarchiving in section-only mode.
- Escaped Markdown archive group labels that resemble task or block syntax, and validated archive merges before removing source tasks.
- Enabled the explicit Toggle Box command to create and restore Markdown checkboxes on eligible prose and list items.
- Removed previously loaded Markdown notes from workspace dependency discovery when discovery settings exclude them.
- Kept escaped Markdown tags literal during task actions and archive cleanup while preserving plain-text dependency IDs.
- Ignored code fences opened directly after Markdown list markers and protected Setext heading titles and underlines from Toggle Box edits.
- Preserved escaped punctuation in partially typed dependency completions and refreshed visible Markdown editors when parser settings change.
- Rejected stale Markdown tree actions after a note is closed and reopened, and preserved CRLF line endings when archiving its entire contents.
- Treated tag arguments as literal text so nested tag examples cannot finish tasks, create dependencies or due dates, control timers, or get removed by status changes.
- Prevented HTML comments in block quotes from hiding later Markdown tasks, and preserved archive and restored-parent names that contain heading syntax.
- Preserved ID and dependency tags separated from another tag by punctuation while keeping reference examples inside tag arguments literal.
- Bounded section-only Markdown task discovery by enclosing list items, including parents outside selected sections, so commands and dependencies do not include following sibling tasks.
- Restored archived Markdown children to their original parent after its timekeeping or completion-cleanup tags change, retaining IDs and other labels when matching parent paths.
- Kept archived Markdown tasks in place when their parent path is ambiguous, while allowing unique deeper destinations below repeated ancestor headings.
- Kept discovered task-file paths consistent with watcher paths on Windows, preventing duplicate or stale file entries after saves and deletions.
- Kept selected Todo text intact when an image attachment cannot be written.
- Preserved relative file and image attachment links in tasks, project titles, and attached notes when archiving into a workspace-root archive. Project titles containing attachment links keep their hierarchy across repeated archives; fenced code examples remain literal.
- Excluded worktree Git metadata, benchmark reports, test samples, and editable logo sources from the VSIX package.

### Version 5.3.0

A large release: nearly 30 new features and well over a hundred fixes since 5.2.0. If you customize statistics conditions or bound a key to `Todo: Toggle Timer`, read the compatibility notes first.

#### Compatibility notes

- Statistics visibility conditions (`todo.statistics.project.enabled` and `todo.statistics.statusbar.enabled`) no longer execute JavaScript. They are evaluated by a restricted expression evaluator that supports token access, comparisons, arithmetic, logical operators, and ternary expressions. Conditions that call functions or assign values are rejected and hide the affected statistics. The default conditions are unaffected.
- `Todo: Toggle Timer` (`todo.toggleTimer`, now bound to `Alt+T`) pauses and resumes the timer of the task under the cursor. The previous behaviour, showing or hiding the status bar timer, moved to `Todo: Toggle Status Bar Timer` (`todo.toggleStatusBarTimer`). Update custom keybindings that relied on the old command.
- The minimum VS Code version is now 1.36, matching the APIs and regular expression syntax the extension already used.
- The extension now activates when a Todo file, Todo view, or Todo command is used, instead of at VS Code startup. [#41](https://github.com/vycdev/vscode-todo-plus-two/issues/41)

#### New features

##### Editing

- Added clickable `file://./` and `file://../` links resolved relative to the current Todo file. [#65](https://github.com/vycdev/vscode-todo-plus-two/issues/65)
- Added `@created` and `@now` completions for inserting the current date/time anywhere in Todo files. [#38](https://github.com/vycdev/vscode-todo-plus-two/issues/38)
- Improved tag completion to suggest unique tag names first and previously used argument values after typing an opening parenthesis. [#80](https://github.com/vycdev/vscode-todo-plus-two/issues/80)
- Added a Todo language surrounding pair so typing `*` wraps selected text in bold markers. [#52](https://github.com/vycdev/vscode-todo-plus-two/issues/52)
- Added an opt-in `todo.automaticSymbol` setting that inserts a new todo box when Enter is pressed at the end of a non-empty todo. [#83](https://github.com/vycdev/vscode-todo-plus-two/issues/83)
- Added opt-in automatic parent completion with `todo.autoCompleteParents`, cascading upwards when `Todo: Toggle Done` completes all nested todos. [#63](https://github.com/vycdev/vscode-todo-plus-two/issues/63)
- Preserved user-authored blank lines after project blocks when folding Todo documents. [#20](https://github.com/vycdev/vscode-todo-plus-two/issues/20)

##### Colors and decorations

- Added strikethrough styling for done todos, enabled by default and configurable with `todo.decorations.done.strikethrough`. [#54](https://github.com/vycdev/vscode-todo-plus-two/issues/54)
- Added configurable coloring for started todos with `todo.colors.started`. [#59](https://github.com/vycdev/vscode-todo-plus-two/issues/59)
- Added urgency coloring for `@due(...)` tags, configurable with `todo.colors.due.*` and `todo.due.soonDays`. [#95](https://github.com/vycdev/vscode-todo-plus-two/issues/95)
- Added optional whole-line background colors for configured special tags with `todo.colors.tags.lineBackground`. [#93](https://github.com/vycdev/vscode-todo-plus-two/issues/93)
- Added a `todo.colors.enabled` setting for using the active syntax theme's colors instead of Todo+ editor colors. [#96](https://github.com/vycdev/vscode-todo-plus-two/issues/96)
- Added TextMate syntax scopes so Todo projects, standard statuses, tags, and formatting are visible in the editor minimap. [#70](https://github.com/vycdev/vscode-todo-plus-two/issues/70)

##### Views and sidebar

- Added a Due sidebar view that groups unfinished `@due(...)` tasks by date and expands today's group. [#68](https://github.com/vycdev/vscode-todo-plus-two/issues/68)
- Added a pending-task badge to the Todo activity bar icon on supported VS Code versions. It stays current for unsaved edits and workspace changes. [#90](https://github.com/vycdev/vscode-todo-plus-two/issues/90)
- Added case-insensitive filtering to the Todo files view, including task text and file paths. [#69](https://github.com/vycdev/vscode-todo-plus-two/issues/69)
- Added a Todo files view toggle and `todo.file.view.showFinished` setting for hiding done and cancelled tasks. [#34](https://github.com/vycdev/vscode-todo-plus-two/issues/34)
- Added an independent `todo.file.view.showComments` setting for optionally showing note lines in the Todo files view. [#15](https://github.com/vycdev/vscode-todo-plus-two/issues/15)
- Added a `todo.file.view.showTags` setting for hiding tags from Todo files view labels. [#23](https://github.com/vycdev/vscode-todo-plus-two/issues/23)
- Added `todo.file.view.icons` so Files view group icons can be configured independently from the Embedded view.
- Added right-click actions to open or change the status of tasks in the Todo files view. [#64](https://github.com/vycdev/vscode-todo-plus-two/issues/64)
- Added direct Open commands to Todo file tree items so selecting a file opens it in the editor. [#71](https://github.com/vycdev/vscode-todo-plus-two/issues/71)
- Centered the editor viewport when navigating to a todo from the embedded or files tree views. [#74](https://github.com/vycdev/vscode-todo-plus-two/issues/74)

##### Time tracking and statistics

- Added task-level timer pausing and resuming with `Todo: Toggle Timer` (`Alt+T`), recorded as PlainTasks-compatible `@toggle(...)` timestamps. [#1](https://github.com/vycdev/vscode-todo-plus-two/issues/1), [#12](https://github.com/vycdev/vscode-todo-plus-two/issues/12)
- Added a `todo.timekeeping.autoToggle` setting to automatically pause other active timers when starting a new task. [#91](https://github.com/vycdev/vscode-todo-plus-two/issues/91)
- Added `todo.hoursPerDay` for a configurable day length in short duration formatting. [#16](https://github.com/vycdev/vscode-todo-plus-two/issues/16)
- Added `man-hours`, `man-days`, and `man-weeks` duration formats with configurable `todo.manHoursPerDay` and `todo.manDaysPerWeek` settings. [#88](https://github.com/vycdev/vscode-todo-plus-two/issues/88)
- Added tag-scoped statistics tokens for todo counts, completion, estimates, and elapsed time, including AND/OR tag selectors. [#81](https://github.com/vycdev/vscode-todo-plus-two/issues/81)
- Added project statistics to the Archive header so estimates can be compared with elapsed time across archived tasks. [#87](https://github.com/vycdev/vscode-todo-plus-two/issues/87)
- Added a command to copy the project at the cursor with its rendered statistics included as text. [#73](https://github.com/vycdev/vscode-todo-plus-two/issues/73)

##### Archiving

- Added an `InSameFile` unarchive command that restores archived tasks, including attached comments, to their original project. Available from the context menu, the command palette (`Todo: Unarchive`), and `Shift+Ctrl+U` / `Shift+Cmd+U`. [#72](https://github.com/vycdev/vscode-todo-plus-two/issues/72)
- Added default `@today` cleanup when archiving or marking todos done/cancelled, configurable with `todo.archive.remove.tags` and `todo.timekeeping.finished.remove.tags`. [#30](https://github.com/vycdev/vscode-todo-plus-two/issues/30), [#13](https://github.com/vycdev/vscode-todo-plus-two/issues/13)

##### Embedded todos

- Added embedded todo detection for inline and multiline Liquid comments, including nested `comment` blocks inside `{% liquid %}` tags. Scans respect raw blocks, avoid duplicate matches, and batch file reads to keep the editor responsive. [#46](https://github.com/vycdev/vscode-todo-plus-two/issues/46)
- Added opt-in Problems view diagnostics for embedded markers through `todo.embedded.problems`. [#60](https://github.com/vycdev/vscode-todo-plus-two/issues/60)
- Added optional context lines to the embedded todos view with `todo.embedded.view.showContext`. Embedded view filters also search visible context lines. [#79](https://github.com/vycdev/vscode-todo-plus-two/issues/79)
- Updated the embedded view from open editor changes so source edits refresh without regenerating the embedded snapshot. [#84](https://github.com/vycdev/vscode-todo-plus-two/issues/84)

##### Export

- Added a command to export the active Todo file as a standalone HTML document, preserving task hierarchy, status, comments, and inline formatting. [#85](https://github.com/vycdev/vscode-todo-plus-two/issues/85)
- Added a command to export the active Todo file as a Markdown task list, preserving hierarchy (including skipped indentation levels), status, literal text, comments, and inline formatting. [#29](https://github.com/vycdev/vscode-todo-plus-two/issues/29)

##### Support

- Added a Sponsor button to the extension page in VS Code, linking to the project's Patreon.

##### Workspace and performance

- Applied enabled workspace `files.exclude` globs when discovering Todo files and embedded todos. [#67](https://github.com/vycdev/vscode-todo-plus-two/issues/67)
- Displayed `todo.file.defaultContent` as a multiline text area in VS Code's Settings editor. [#51](https://github.com/vycdev/vscode-todo-plus-two/issues/51)
- Replaced Moment with the `moment-mini` package alias to reduce bundled date-library size. [#55](https://github.com/vycdev/vscode-todo-plus-two/issues/55)
- Updated the VS Code-bundled ripgrep fallback to use the supported `vscode-ripgrep` module lookup. [#42](https://github.com/vycdev/vscode-todo-plus-two/issues/42)

#### Fixes

##### Archiving

- Preserved unsaved archive buffers, serialized simultaneous transfers, and replaced closed archive files only after a complete write. Failed writes, stale source documents, and rejected editor edits keep source tasks intact.
- Preserved archive task order, sibling project structure, attached comment indentation, and standalone notes when removing empty projects.
- Preserved empty lines between the working section and the Archive header when archiving tasks. [#58](https://github.com/vycdev/vscode-todo-plus-two/issues/58)
- Preserved tab-indented tasks when creating an archive under a space-configured editor, and retained nested task indentation when source and archive use different indentation styles. [#39](https://github.com/vycdev/vscode-todo-plus-two/issues/39)
- Preserved CRLF line endings when creating new archive files and when merging tasks into existing ones.
- Fixed date-sorted archiving so consecutive finished todos are ordered by their own completion dates.
- Fixed archiving so todo titles containing a colon are not mistaken for project headers and discarded.
- Fixed archive project matching when a project name contains the configured project-path separator.
- Fixed configured archive and completion tag cleanup so tags inside inline code are preserved, shorter tag names do not corrupt longer tags containing digits or punctuation, and tags followed by terminal punctuation are still removed.
- Kept tag cleanup and hidden-tag labels working after an unmatched backtick, while preserving tags inside complete inline code spans.
- Preserved punctuation immediately before a completion or elapsed-time tag when reopening a task.

##### Task commands and dependencies

- Made `Todo: Toggle Done` (`Alt+D`) and `Todo: Toggle Cancelled` (`Alt+C`) respond immediately for tasks without `@depends(...)`. They previously scanned every workspace Todo file first, which took several seconds in large workspaces and discarded the toggle if the file was edited meanwhile.
- Prevented task commands from applying stale edits after dependency checks or pickers, kept tree actions bound to their target editor, and excluded unselected tasks at the start of a selection's ending line.
- Fixed dependency checks being skipped when toggling directly between done and cancelled states. [#153](https://github.com/vycdev/vscode-todo-plus-two/issues/153)
- Fixed dependency indexing for IDs such as `constructor` and `__proto__`, and stopped disposed diagnostic providers from republishing results.
- Fixed dependency indexing so `@id` and `@depends` references in non-task comment lines are ignored, and one unreadable or removed Todo file no longer hides dependencies from other workspace files.
- Fixed dependency parsing so `@id(...)` and `@depends(...)` directly attached to words or backticks, or inside inline code, are not treated as task links.
- Fixed dependency diagnostics staying visible after an unsaved Todo document is closed.
- Fixed automatic parent completion so indented project sections remain separate task hierarchies.

##### Time, estimates, and statistics

- Recalculated calendar and natural-language time estimates as time passes instead of reusing stale cached durations, while keeping running timer estimates anchored to their start time across edits.
- Rejected impossible ISO and slash-formatted calendar dates in time estimates instead of silently rolling them into another month.
- Rejected impossible `@due` dates written with single-digit month, day, or hour components instead of letting natural-date parsing roll them into a different day.
- Accepted an explicit leading `+` in time estimates and other duration expressions, alongside existing negative durations.
- Fixed duration strings such as `3 hours` and `1 week` so they are calculated from the supplied base date instead of the current time.
- Fixed numeric-looking tags such as `@1.` being interpreted as time estimates and corrupting remaining-time statistics. [#18](https://github.com/vycdev/vscode-todo-plus-two/issues/18)
- Fixed shorthand estimates directly attached to words, such as `release@2h`, being counted as task estimates.
- Fixed time tags on comments or project headers being counted as estimates for the preceding pending todo.
- Fixed compact and explicit estimate tags followed by terminal punctuation being left out of statistics.
- Fixed zero-length short durations so rapidly completed tasks record `@lasted(0s)` instead of an empty elapsed tag.
- Fixed clock durations so they round-trip through elapsed-time statistics, including zero-length timers.
- Fixed man-time elapsed formats so generated `@lasted`/`@wasted` tags use the configured work schedule, represent zero-length durations as `0s`, and remain included in statistics. [#88](https://github.com/vycdev/vscode-todo-plus-two/issues/88)
- Fixed short-duration weeks and years to use the configured `todo.hoursPerDay` day length consistently.
- Fixed timestamp-free `@started` tags so they no longer produce an invalid status-bar timer or an empty elapsed-time tag.
- Fixed invalid statistics visibility expressions so they hide the affected statistics instead of interrupting extension updates.
- Fixed the statistics status bar retaining stale text or tooltip content when a configured template renders empty.
- Fixed the Due view so `todo.due.soonDays: 0` keeps future tasks out of the soon window.

##### Parsing, tags, and completion

- Fixed tag parsing when `todo.tags.names` is empty so normal tags no longer freeze document parsing.
- Fixed unfinished tag arguments so they no longer consume subsequent Todo lines.
- Fixed `@done` and `@cancelled` examples inside inline code being treated as task status tags.
- Fixed repeated inline-formatting delimiters such as `**bold**` being partially decorated as malformed single-delimiter formatting.
- Fixed indentation detection staying stale after a Todo document is reindented.
- Fixed background Todo document parsing so items are not bound to an unrelated active editor, and text-only parsing no longer accesses unavailable VS Code document APIs.
- Fixed smart tag completion so normal tags beginning with reserved or configured tag names remain suggested.
- Fixed `todo.tags.namesInference` so disabling it suppresses inferred tag name completions.
- Fixed tag argument and timestamp completions being offered inside inline code spans, including multi-backtick spans.
- Offered known tag-argument completions inside auto-closed parentheses without inserting a duplicate closing parenthesis.

##### Relative file links

- Preserved balanced closing parentheses, brackets, and braces in relative file-link filenames, including URL-encoded brackets, while excluding surrounding punctuation.
- Ignored empty relative file links wrapped in punctuation or spelled with dot path segments, instead of linking to the Todo document's directory.
- Recognized mixed-case `file://` URI schemes in relative Todo file links.

##### Views, decorations, and status bar

- Refreshed timers, statistics, due state, decorations, and view filters after text and configuration changes, including edits that keep the same length, updates to background editors, and due-date rollover at midnight.
- Fixed symbol parenting, indentation setting changes, decoration range subtraction, dependency completion boundaries, signed duration parsing, and elapsed-only statistics templates.
- Fixed project and special-tag decorations so color and tag settings refresh without a restart. [#24](https://github.com/vycdev/vscode-todo-plus-two/issues/24), [#2](https://github.com/vycdev/vscode-todo-plus-two/issues/2)
- Fixed decoration ranges so repeated captured text highlights the final captured segment instead of an earlier duplicate.
- Fixed decoration-line caching so editors no longer depend on VS Code's undocumented private IDs for isolated snapshots.
- Fixed the Todo files view so hiding finished tasks keeps finished parents that contain unfinished descendants.
- Fixed the live timer and statistics status bar items so alignment and priority changes apply without reloading VS Code.
- Fixed embedded todo type icons so changes to `todo.colors.types`, `todo.colors.dark.types`, and `todo.colors.light.types` apply without restarting VS Code and in their matching themes.
- Fixed Markdown export showing literal strikethrough markers for cancelled tasks with no text, and preserved code spans containing three or more spaces.

##### Embedded todos

- Serialized file scans and provider initialization, preserved unsaved editor content, and cancelled watcher callbacks, refresh timers, and provider work during disposal.
- Serialized embedded view file refreshes so overlapping filesystem and editor updates cannot duplicate search results.
- Bounded external-search command lengths, retained partial search results, and parsed multiple `ag` matches on one line. Invalid or empty-match embedded regex settings no longer crash or freeze the extension.
- Fixed embedded todo parsing so plain `--` in a todo message no longer truncates the embedded view entry. [#33](https://github.com/vycdev/vscode-todo-plus-two/issues/33)
- Fixed embedded todo parsing for file paths that start with a number.
- Fixed repeated identical embedded todo markers on one line so each entry keeps its own source-code prefix.
- Fixed embedded todo scanning and external-search result parsing for files and tool output that use classic Mac carriage-return line endings.
- Fixed embedded todo result parsing so orphaned line records emitted before their file heading are ignored instead of creating results without a file path.
- Skipped false embedded-todo scan candidates when custom expressions match without a non-empty marker.
- Fixed the ripgrep embedded-todo provider to emit the uncolored, line-numbered heading format expected by its result parser.
- Fixed the JavaScript embedded provider's initial scan so custom `todo.embedded.regex` markers are discovered.
- Fixed embedded provider changes so switching `todo.embedded.provider` takes effect without reloading VS Code.

##### Files, workspace, and settings

- Enforced `todo.followSymlinks` consistently across file discovery, literal glob prefixes, watchers, and document updates. Shared discovery now handles overlapping roots and inaccessible files consistently.
- Sped up Todo file discovery by scanning each workspace once for all `todo.file.include` globs and skipping the contents of excluded folders. Fixed discovery finding no Todo files when the workspace itself is inside a folder that matches `todo.file.exclude`, such as `out` or `build`.
- Fixed default Todo file discovery globs so valid Todo files are not hidden by an overly broad dot-directory exclude. [#3](https://github.com/vycdev/vscode-todo-plus-two/issues/3), [#11](https://github.com/vycdev/vscode-todo-plus-two/issues/11)
- Kept scanning accessible workspace roots for Todo files and embedded todos when another path cannot be read. [#9](https://github.com/vycdev/vscode-todo-plus-two/issues/9)
- Fixed Todo wrapper lookup and file grouping so similarly prefixed sibling folders are not treated as part of a workspace root.
- Fixed workspace root matching when Windows or macOS path casing differs.
- Fixed Todo file grouping so same-named roots in multi-root workspaces remain separate in the files view.
- Guarded embedded and Todo-file batch settings against zero, negative, fractional, and non-finite values that could stall scanning or produce invalid batches.
- Fixed fulfilled promise batches so errors in optional rejection observers do not discard successful results.
- Fixed configuration schemas so the `ag` and `rg` argument settings accept string arrays, the automatic embedded provider can be selected, status bar timer settings accept their boolean and numeric priority values, and embedded include/exclude settings reject non-string globs.

##### Documentation

- Fixed the README contributing-guide link and corrected the command palette documentation.

#### Development

- Reduced the extension download size by no longer packaging dependencies that are already bundled into the extension.
- Added source/test type checking and Windows/Linux CI, pinned compatible compiler/API declarations, removed the obsolete VS Code downloader and unused donation dependency, and aligned formatting with the documented two-space indentation and LF line endings.

### Version 5.2.0

- Added portable task links with manual `@id(...)` anchors and cross-file `@depends(...)` references. Ctrl/Cmd-click or press `F12` to open a referenced task.
- Added a picker for dependencies whose ID matches multiple tasks.
- Added configurable colors for task IDs and dependency links with `todo.colors.id` and `todo.colors.dependency`.
- Added missing-ID warnings, dependency ID completion, dependency insertion/search, dependent lookup, and safe workspace-wide ID renaming.
- Prevented finishing a task while any referenced task is unfinished or missing. Duplicate IDs are treated as dependencies on all matching tasks.

### Version 5.1.0

- Added new `todo.archive.type` setting — controls where archived todos are stored: in the same file, in a single workspace-level archive file, or in
  per-file archive files (default: `InMultiSeparateFile`).
- Removed `todo.indentation` in favour of automatic detection based on vscode settings.
- Improved archiving by preserving projects structure and merging tasks into already existing archived projects, https://github.com/vycdev/vscode-todo-plus-two/issues/32
- Added unit tests

### Version 5.0.0

- Changed icon and package settings
- Updated docs and references
- Added `CONTRIBUTING.md`
- Improve code quality by formatting everything using prettier
- Replace `rm -rf` with `rimraf` for windows compatibility
- Added `launch.json` and `tasks.json` for easier debugging in vscode
- Removed support for other symbols other than ☐ ✔ ✘
- Add support for markdown style tasks (`- [ ]` and `- [x]` only)
- `todo.symbols` is no longer limited to supported symbols, any symbol can be used
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/36
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/37
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/78
- Performance improvements including two new settings `todo.embedded.batchSize` and `todo.file.batchSize`. https://github.com/vycdev/vscode-todo-plus-two/issues/75
- Introduced `todo.embedded.showComments` defaulting to `false` to reduce clutter in the sidebar. https://github.com/vycdev/vscode-todo-plus-two/issues/97
- Added `todo.followSymlinks` (default: `false`) — when enabled the extension will follow symbolic links during file enumeration; results are deduplicated by realpath to avoid duplicate targets, but enabling this can increase traversal time and should be used only when you need symlinked files included. Fixes: https://github.com/vycdev/vscode-todo-plus-two/issues/43
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/50
- Embedded: per-file refresh + non-empty-file caching to speed single-file edits. This will further improve performance in big projects. https://github.com/vycdev/vscode-todo-plus-two/issues/99
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/45
- Fixed: https://github.com/vycdev/vscode-todo-plus-two/issues/28

### Version 4.18.4

- Ensuring ts-loader doesn’t prevent production builds to be made
- Deleted repo-level github funding.yml
- Added a dialog announcing the fundraising

### Version 4.18.3

- Updated one regex matching projects to behave more predictably
- Temporarily disabled support for AG and RG as embedded todos providers as a workaround

### Version 4.18.2

- Improved support for project titles that contain a colon

### Version 4.18.1

- Ensuring the only-active-file filter works

### Version 4.18.0

- Added "venv" to the excluded paths
- Added two new statistics tokens: `est-finished` and `est-finished-percentage`

### Version 4.17.1

- Fixed some dependencies issues

### Version 4.17.0

- Added the "est-total" statistics token
- Minor style changes

### Version 4.16.0

- Added built-in support for more filenames

### Version 4.15.0

- Timekeeping: added support for the “hours” format

### Version 4.14.1

- Hiding project-level statistics by default if a project doesn’t contain any todo

### Version 4.14.0

- Ensuring that tags starting with a colon are supported too (e.g. `@:foo`)
- Updated icons, using the new outline style
- Embedded view: added support for filtering todos by file path
- Embedded view: added a couple of standalone commands for filtering/unfiltering
- Embedded view: added a button for viewing only the embedded todos of the active file
- Added a “Todo: Embedded View - Toggle View All Files” command
- Improved support for JSDoc-like comments

### Version 4.13.2

- Always showing project statistics by default, even if all of its todos are completed

### Version 4.13.1

- Statistics: removed tags limit

### Version 4.13.0

- Embedded: excluding changelog files

### Version 4.12.0

- Added Alt+Enter as an alias to Cmd/Ctrl+Enter

### Version 4.11.4

- Ensuring curly braces in regexes are properly escaped

### Version 4.11.3

- Avoiding using chokidar

### Version 4.11.2

- Readme: added a link to Notable

### Version 4.11.1

- Ignoring folders named `release` or `releases`

### Version 4.11.0

- Fixed a regression regarding url-tags
- Embedded: addded support for Dust.js
- Embedded: added support for Mustache and Handlebars

### Version 4.10.1

- Improved support for projects with tags

### Version 4.10.0

- Added support for dark/light theme switching

### Version 4.9.4

- Readme: using hi-res logo

### Version 4.9.3

- Outputting modern code (es2017, faster)
- Using "Debug Launcher" for debugging

### Version 4.9.2

- Files view: ensuring external/global files outside of the home directory are supported

### Version 4.9.1

- Files view: improved support for extarnal/global files

### Version 4.9.0

- Smart indentation detection

### Version 4.8.6

- Views: properly removing unnecessary groups

### Version 4.8.5

- Fixed a regression caused by using WebPack

### Version 4.8.4

- Lazily importing expensive dependencies

### Version 4.8.3

- Fixed a regression

### Version 4.8.2

- Bundling with webpack

### Version 4.8.1

- Consts: faster initialization

### Version 4.8.0

- Lazily inizialising the embedded provider
- Refreshing the views automatically

### Version 4.7.0

- Added single-cursor multi-line toggle support
- Add `[lasted]`, `[wasted]` and `[elasped]` statistics tokens
- Ensuring lazily evaluated tokens are only evaluated if they are actually needed
- Computing expensive statistics tokens only if they are used

### Version 4.6.1

- Embedded: add support for `//TODO (foo)`
- Embedded: added support for JSDoc-style comments
- Embedded view: ensuring the supported dot files are not excluded

### Version 4.6.0

- Improved mouse support

### Version 4.5.2

- Readme: added an option for jumping to the demo section

### Version 4.5.1

- Added an `todo.archive.sortByDate` option
- Archive: fixed a few bugs and improved performance

### Version 4.4.5

- Fixed file-change detection
- Files: excluding dot-directories by default
- Simplified exclude globs

### Version 4.4.4

- Excluding the “\*\*/static” directory by default

### Version 4.4.3

- Properly detecting the level of tab-indented todos

### Version 4.4.2

- Ackmate: ensuring new line characters are matched

### Version 4.4.1

- RG: normalizing paths under Windows

### Version 4.4.0

- Added word-based suggestions

### Version 4.3.2

- Embedded: updated regex

### Version 4.3.1

- Added `todo.file.include` and `todo.file.exclude` settings
- RG: finding the binary faster

### Version 4.3.0

- Autocompletion: added support for tags inference

### Version 4.2.1

- Updating the configuration dynamically
- Embedded: updated exclude globs
- Embedded: excluding the `vendor` directory
- RG: properly checking if it’s included with VSC

### Version 4.2.0

- Ensuring dot files are considered
- Files view: added multi-root and multi-file support

### Version 4.1.2

- Exclude directory `target`, used in Rust
- Added an hint about the `todo` command
- Improved support for `ag` and `rg`

### Version 4.1.1

- ripgrep: checking if lookarounds are being used
- Added a `todo.embedded.regexFlags` setting
- File view: trimming labels
- Embedded regex: improved description capturing
- Embedded: added support for todos like `//TODO(bob)`
- Embedded view: added a context menu option for opening files
- AG/RG: added support for `include` and `exclude` patterns

### Version 4.1.0

- Embedded: selecting the actual todo on click
- Embedded: added support for The Silver Searcher and ripgrep

### Version 4.0.6

- Checking if the configuration is valid

### Version 4.0.5

- Normalizing paths under Windows

### Version 4.0.4

- Embedded view: forcing types to be uppercase
- Embedded view: added back filetype icons
- Embedded view: fixed file labels under Windows

### Version 4.0.3

- Views: showing a message in the absence of actual content
- Embedded view: removed filetype icons in favor of more robust labels

### Version 4.0.0

- Renamed `todo.file` setting to `todo.file.name`
- Renamed `todo.defaultContent` setting to `todo.file.defaultContent`
- Added a `File` activity bar view

### Version 3.0.0

- Embedded: added a custom view to the activity bar
- Embedded: added some settings for improved grouping customization
- Embedded: ignoring binary files
- Embedded: improved performance on subsequent queries

### Version 2.3.0

- Added breadcrumb support
- Embedded: fixed support for CRLF mode

### Version 2.2.1

- Embedded: added support for AppleScript-like style comments

### Version 2.2.0

- Added support for the new “Outline” view

### Version 2.1.4

- Embedded: fixed support for folders and files names containing special characters

### Version 2.1.3

- Fixed the `todo.statistics.statusbar.ignoreArchive` setting

### Version 2.1.2

- Symbols: improved indentation
- Statistics: ensuring all instances of each token get replaced

### Version 2.1.1

- Readme: documented `Toggle Timer` command
- Ensuring only non-preview editors get opened

### Version 2.1.0

- Statistics: ensuring the statusbar item gets hidden when there are no files open
- Replaced `Todo: Start` with `Todo: Toggle Start`
- Estimate tag: improved regex
- Added a timer for started todos
- Added a `Todo: Toggle Timer` command

### Version 2.0.2

- Embedded: removed todos counter in favor of project-level statistics
- Statistics: fixed a typo

### Version 2.0.1

- Statistics: added a `[tags]` token
- Archive: avoiding creating it if there’s nothing to write in it
- Improved support for tagging projects

### Version 2.0.0

- Major refactoring
- Substantial performance improvements
- Removed support for triple-backticks code blocks
- Removed support for tags inside code blocks
- Symbols: showing also the parent symbol
- Archive: added an option for removing empty projects
- Archive: added an option for removing extra empty lines
- Statistics: added support for a JS expression as the `enabled` condition
- Statistics: added a `[comments]` token
- Statistics: added a `[projects]` token
- Statistics: improved support for `\t` as the indentation character
- Settings: renamed `todo.symbols.cancel` to `todo.symbols.cancelled`
- Settings: renamed `todo.colors.cancel` to `todo.colors.cancelled`
- Commands: renamed `todo.toggleCancel` to `todo.toggleCancelled`

### Version 1.18.2

- Project decorations: ensuring they get cleared when there are no more projects
- Fixed a regression when removing tags

### Version 1.18.1

- Supporting interacting with all support-but-not-setted symbols
- Performance improvements

### Version 1.18.0

- Readme: better separation between supported symbols
- Readme: improved embedded todos description
- Added some settings for disabling writing the time in `@created/started/done/cancelled`
- Considering any todo with `@done` or `@cancelled` as finished
- Project statistics: showing pending todos by default
- Added support for using the same symbol for everything
- Now compatible with TaskPaper

### Version 1.17.0

- Using `RegExp#test` instead of `String#match` whenever possible
- Added some date-diffing-related utilities
- Added an option for setting the time format inside `@lasted/wasted`
- Added support for time estimates

### Version 1.16.0

- Added a couple of settings for customizing the `@project` tag
- Added project-level statistics

### Version 1.15.0

- Archive: added a `@project` tag

### Version 1.14.0

- Archive: archiving comments too

### Version 1.13.1

- Improved tag removal logic
- Preserving cursors positions

### Version 1.13.0

- Statistics: simplified tokens retrieval logic
- Added a `Go to Symbol` provider

### Version 1.12.0

- Added some statistics to the statusbar

### Version 1.11.1

- Fixed a regression regarding toggling indented todos

### Version 1.11.0

- Timekeeping: added support for a @created tag
- Requiring a whitespace character after symbols

### Version 1.10.7

- Removed `todo.embedded.limit` setting
- Emebedded: filtering out `**/third_party` by default too

### Version 1.10.6

- Embedded: showing a counter of todos under each type

### Version 1.10.5

- Updated `todo.embedded.regex`, adding support for todos inside HTML-style comments

### Version 1.10.4

- Added support for `[]` as a box symbol

### Version 1.10.3

- Recommending the [Highlight](https://marketplace.visualstudio.com/items?itemName=fabiospampinato.vscode-highlight) extension
- Embedded: improved support for things like “//TODO”

### Version 1.10.2

- Readme: updated `todo.embedded.regex`
- Updated `todo.file` description

### Version 1.10.1

- Added support for embedded todos without a description
- Embedded todos: fixed links to files in Windows

### Version 1.10.0

- Recognizing a few more embedded todos

### Version 1.9.1

- Updated readme

### Version 1.9.0

- Tags: removed restriction for the `_` character
- Added support for embedded todos

### Version 1.8.3

- Added taskpaper to the keywords
- Reordered keywords

### Version 1.8.1

- README: specify plugin author on install command
- Restricting single backtick codes to a single line
- Added support for special tags with arguments

### Version 1.8.0

- Added very basic support for TaskPaper

### Version 1.7.2

- Updated readme

### Version 1.7.1

- Properly getting the path of the currently active document

### Version 1.7.0

- Added basic `Archive` functionalities
- Added `Timekeeping` functionalities
- Todo: fixed toggling of line containing only `☐`
- Readme: linked `Demo` to the actual demo todo

### Version 1.6.1

- Added support for comments starting with a double dash
- Ensuring projects inside a code block don’t get decorated
- Added triple backticks (```) code blocks supports

### Version 1.6.0

- Added support for code blocks
- Reduced probability that formatting is applied where not intended

### Version 1.5.3

- Fixed multi-cursor support

### Version 1.5.2

- Replaced `resourceLangId` with `editorLangId`

### Version 1.5.1

- Ensuring most emails are not recognized as tags

### Version 1.5.0

- Improved support for comments containing commas and tags
- Added `X` and `[X]` to the supported symbols
- Ensuring special tags are not confused with normal tags starting with the same characters
- Added support for tags inside todos and comments
- Fixed a Windows incompatibility

### Version 1.4.0

- Added 3 commands to the command palette
- Running keybindings only when editing a todo file
- Fixed tags completion
- Added an option for disabling markdown-like formatting

### Version 1.3.2

- Updated readme

### Version 1.3.1

- Fixed a regex

### Version 1.3.0

- Added multi-root support

### Version 1.2.2

- Added support for "⬜" as a box symbol

### Version 1.1.2

- Added a link to Projects+ Todo+

### Version 1.1.1

- Minor code reorganization

### Version 1.0.1

- Ensuring leading spaces won’t get decorated
- Updated readme

### Version 1.0.0

- Initial release
