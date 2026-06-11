# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-aes2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-aes2.s`
Positive SVE crypto extension test for tuple AES instructions (`aesd`, `aese`, `aesdimc`, `aesemc`) and polynomial multiply (`pmlal`, `pmull`). It stresses pair and quad byte tuples plus `zN.q[M]` lane selection at both low/high boundaries; integration-wise this hits parser and encoder logic for tuple crypto operations. Study note: the labeled blocks `a:`..`j:` make it easier to correlate individual instruction families in expected disassembly output.
