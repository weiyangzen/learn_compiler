# Research: sources/binutils-gdb/gas/sb.c

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/sb.c`
- Purpose: dynamic string-buffer implementation used heavily by macro parsing/expansion and scrubbed input assembly.
- Core operations: `sb_build`/`sb_new`/`sb_kill`, append helpers (`sb_add_char`, `sb_add_string`, `sb_add_buffer`, `sb_add_sb`), reset/terminate, and token-scanning helpers (`sb_skip_white`, `sb_skip_comma`).
- Important internal logic: `sb_check` grows capacity geometrically, with overflow guard via `as_fatal("string buffer overflow")`; buffers are not guaranteed stable during growth.
- Scrubbing integration: `sb_scrub_and_add_sb` feeds an `sb` through `do_scrub_chars` using the local `scrub_from_sb` callback, allowing preprocessor-style transformations to expand data before append.
- Dependencies: `as.h`, `sb.h`, scrubber functions from input scrubbing, and parser whitespace classification from `read.h` macros.
- Risks/study notes: callers must not retain `ptr->ptr` across growth. The scrub path relies on shared static state (`sb_to_scrub`, `scrub_position`), so it is not reentrant.
