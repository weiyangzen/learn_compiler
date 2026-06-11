# Research: sources/binutils-gdb/gas/sb.h

Source group: `group-000211-0b5a76daeb49`
Grouped report: `Docs/researches/groups/group-000211-0b5a76daeb49_research.md`

## `sources/binutils-gdb/gas/sb.h`
- Purpose: header for the `sb` string-buffer abstraction and scrubber insertion hooks.
- Important type: `struct sb { char *ptr; size_t len; size_t max; }`, a mutable heap-backed growable byte buffer with explicit length.
- Exposed operations: construction/destruction, appends, reset/terminate, whitespace/comma skipping, and `sb_scrub_and_add_sb`.
- Integration role: used prominently by macro capture/expansion, line buffering, and input substitution; also declares `enum expansion` plus `input_scrub_include_sb` for reinserting expanded text into the parser stream.
- Risks/study notes: the contract is intentionally simpler than obstacks but still manual; termination is explicit via `sb_terminate`, and consumers must treat `len` as authoritative rather than assuming NUL-termination mid-build.
