# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sme2-3.s`
Positive GAS acceptance test for SME2 64-bit tuple memory ops: `ld1d`, `ldnt1d`, `st1d`, and `stnt1d`. It stresses contiguous and strided `z` groups of size 2 and 4, predicate-as-counter operands `pn8..pn15`, base+`mul vl` immediates, and register-offset forms with `lsl #3`; integration-wise this exercises operand parsing and encoding selection for SME2 load/store families. Study note: the value is in boundary shapes and addressing modes, not runtime semantics; repetition helps detect off-by-one mistakes in tuple alignment and offset-range checks.
