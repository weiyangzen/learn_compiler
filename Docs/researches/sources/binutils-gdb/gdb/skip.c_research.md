# Research: sources/binutils-gdb/gdb/skip.c

Source group: `group-000354-74054285cfa8`
Grouped report: `Docs/researches/groups/group-000354-74054285cfa8_research.md`

## `sources/binutils-gdb/gdb/skip.c`
- Purpose: implements GDB’s `skip` facility for suppressing stepping into selected files/functions, including CLI commands, persistence (`save skip`), matching logic, and selftests for globbed file rules.
- Core state is `skiplist_entries` (`std::list<skiplist_entry>`) plus `highest_skiplist_entry_num`; each `skiplist_entry` stores file/function selectors, glob/regexp mode, precompiled regexes, enable state, and a stable numeric id.
- File matching has two paths: exact-ish filename matching via `do_skip_file_p`, and glob matching via `do_skip_gfile_p`; glob patterns are translated by `glob_to_regexp`, with custom handling for `**`, bracket expressions, path separators, case-insensitive filesystems, and DOS separators.
- Important helpers are `glob_bracket_expr::{parse,to_string,end}`, `sanitize_range`, `character_class_matches_dir_separator`, and `do_skip_gfile_p`; these exist to preserve `fnmatch`-like semantics while moving implementation to regex matching.
- CLI integration is broad: `skip`, `skip file`, `skip function`, `skip enable`, `skip disable`, `skip delete`, `info skip`, and `save skip`; option parsing uses `gdb::option` definitions in `skip_option_defs`, and completion is wired through `skip_command_completer`/`complete_skip_number`.
- Runtime integration point is `function_name_is_marked_for_skip`, which is the exported predicate used by step control to decide whether a frame/function should be auto-skipped.
- Debug/configuration hook is maintenance setting `set debug skip`, backed by `debug_skip` and `skip_debug_printf`.
- Tests are embedded under `GDB_SELF_TEST`; `test_skip_gfile_matching` exercises many edge cases: `**`, regex-special literals, bracket ranges, character classes, absolute paths, leading dots, case-insensitive filesystems, and DOS separators.
- Risks: behavior is platform-conditional (`HAVE_CASE_INSENSITIVE_FILE_SYSTEM`, `HAVE_DOS_BASED_FILE_SYSTEM`), so correctness depends on compile-time host assumptions; `glob_to_regexp` is subtle and easy to regress if range/path semantics change.
- Study notes: this file is both user-facing command plumbing and low-level pathname semantics; the most important code paths are `glob_to_regexp`, `do_skip_gfile_p`, and `function_name_is_marked_for_skip`.
