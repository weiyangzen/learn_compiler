# Research: sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sme2.s

Source group: `group-000216-e7940d3634aa`
Grouped report: `Docs/researches/groups/group-000216-e7940d3634aa_research.md`

## `sources/binutils-gdb/gas/testsuite/gas/aarch64/sve-bfscale-sme2.s`
Positive SME2 BF16 scaling/multiply test. It covers scalar-vector `bfscale` plus pair/quad tuple `bfscale` and `bfmul`, in both tuple+scalar and tuple+tuple forms, with edge registers and complete group tying; integration-wise this validates the SME2 BF16 tuple arithmetic encodings. Study note: the section names (`bfscale_2x1`, `bfmul_4x4`, etc.) map directly onto operand-group geometry.
