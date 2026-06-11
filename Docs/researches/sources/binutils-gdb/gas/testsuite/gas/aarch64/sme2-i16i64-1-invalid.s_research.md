# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-1-invalid.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-i16i64-1-invalid.s`
Negative test for integer accumulation into `za.d` from `.d` tuples, including plain `add` and tuple/scalar or tuple/tuple variants. It rejects bad ZA selectors, tuple starts, mixed widths, malformed `vgx` modifiers, and wrong scalar register classes, protecting the signed/unsigned 16-to-64 accumulation syntax. Study note: the illegal cross-width cases (`za.s` with `.d` tuples, `.s` tuples with `.d` ZA) are the key type-safety checks.
