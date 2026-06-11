# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-sve2p1.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-4-sve2p1.s`
Positive SVE2.1-flavored acceptance test for `ld1h`/`ldnt1h`/`st1h`/`stnt1h` in tuple forms. Coverage centers on pair and quad contiguous tuples, `pn` predicates, base+`mul vl` immediates, and register-offset forms with `lsl #1`; the filename indicates this variant is expected under `+sve2p1` rather than full SME2. Study note: compare with `sme2-4.s` to see the same syntax accepted under two architecture feature paths.
