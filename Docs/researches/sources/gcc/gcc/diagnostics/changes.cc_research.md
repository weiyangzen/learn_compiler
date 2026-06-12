# Research: sources/gcc/gcc/diagnostics/changes.cc

## Purpose
Implements fix-it application over cached source files and can materialize the edited file text or a unified diff. The file is the concrete engine behind `diagnostics::changes::change_set`, turning `rich_location` fix-it hints into per-file and per-line edit state.

## Important APIs/Data Structures
`change_set` owns validity state, a `file_cache &`, and a `typed_splay_tree<const char *, changed_file *>`. `changed_file` groups edits for one source file and can emit edited content or diff hunks. `changed_line` stores mutable line content, `line_event` column-shift history, and predecessor `added_line` records used for whole-line insertions.

## Control Flow
`change_set::add_fixits` rejects impossible rich locations and applies each `fixit_hint`. `apply_fixit` expands start/end locations, rejects cross-file or cross-line edits, then delegates to `changed_file`. `changed_line::apply_fixit` rewrites the line buffer, records a `line_event`, and treats trailing-newline replacements as inserted predecessor lines. Diff generation walks changed lines, merges nearby edits into hunks, and prints old/new runs with context lines.

## Dependencies
Uses GCC line maps and `expand_location`, `rich_location`/`fixit_hint`, `pretty_printer`, `diagnostics/color.h`, `diagnostics/file-cache.h`, `typed-splay-tree.h`, and selftest utilities.

## Integration Points
`diagnostics::context` allocates a `change_set` when parseable fix-it output or patch generation is desired and calls `add_fixits` only for auto-applicable fix-its after a diagnostic is emitted. Selftests invoke `get_content`, `get_effective_column`, and `generate_diff` directly.

## Risks
The model only accepts single-file, single-line replacements; any richer fix-it invalidates the entire `change_set` atomically. Filenames are borrowed, not copied, so caller lifetime matters. Newline handling is intentionally narrow: only newline-at-end insertions that become whole predecessor lines are represented. Unreadable files or out-of-range columns also poison the entire set.

## Test/Build Signals
Contains extensive `CHECKING_P` selftests covering inserts, deletes, replacements, newline insertions, multiple edits with column remapping, invalid line/column cases, unreadable files, and unified diff generation. This file is therefore a high-signal place to understand intended edit semantics and failure modes.
