# Research: sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-mips16-micromips.s

Source group: `group-000164-22431ecdee3f`
Grouped report: `Docs/researches/groups/group-000164-22431ecdee3f_research.md`

## `sources/binutils-gdb/binutils/testsuite/binutils-all/mips/mixed-mips16-micromips.s`
Purpose: mixed MIPS16 and microMIPS object. Key symbols/config: `foo` under `.set mips16` with embedded object `.foo.data`, and `bar` under `.set micromips` using `jrc`; padding follows. Integration: stresses toolchains that must switch decoding modes across symbols in one file. Risks/study: local data inside the MIPS16 function section is notable for symbol/range reporting.
