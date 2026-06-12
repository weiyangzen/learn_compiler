# Research: sources/bison/src/fixits.c

- Purpose: Stores registered fix-it edits, prints them in GCC/Clang-compatible parseable form, and applies them back to the grammar source file.
- Important APIs/data structures: Internal `fixit` struct with `location` and replacement text, global sorted `gl_list_t fixits`, helpers `fixit_new`, `fixit_cmp`, `fixit_free`, `fixit_print`, and public APIs from the header.
- Control flow: `fixits_register` lazily creates a sorted list and inserts each edit in source order, optionally echoing parseable `fix-it:` lines; `fixits_run` renames the original file to a backup, streams through the backup while splicing in replacements or deletions, then reports the update and keeps the backup alongside it.
- Dependencies: `files.h`, `getargs.h`, gnulib list containers, quoting/error helpers, and low-level stdio/file renaming.
- Integration points: Tied to `feature_fixit` and `update_flag` flows, and driven by diagnostics produced in `complain.c`.
- Risks: Overlapping or inconsistent edits are not explicitly rejected here, so correctness depends on producers registering compatible ranges; rewriting is line/byte-position based and can pad with spaces if requested offsets exceed the actual line.
- Test/build signals: Parseable `fix-it:` stderr output, backup-file creation, and the final “file was updated” message are the main observable behaviors for tests.
