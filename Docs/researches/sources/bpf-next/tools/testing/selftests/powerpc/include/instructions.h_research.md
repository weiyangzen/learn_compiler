# Research: sources/bpf-next/tools/testing/selftests/powerpc/include/instructions.h

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/include/instructions.h`
Purpose: central definition of raw Power ISA instruction encodings used by tests, notably `copy`, `paste`, and prefixed load/store forms. Important symbols are `COPY/PASTE` encoders, inline wrappers like `copy_first()`, opcode constants such as `PPC_INST_COPY_FIRST`, and the `PREFIX_MLS` / `PREFIX_8LS` macro families used by alignment tests. Integration spans alignment and instruction-feature tests; risk is that inline-asm string construction must match assembler expectations exactly.
