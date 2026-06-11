# Research: sources/elfutils/backends/riscv_reloc.def

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/riscv_reloc.def`
Purpose: RISC-V relocation manifest. Important config: runtime relocations, branch/jump/call forms, HI20/LO12, TLS, arithmetic patch relocs, `RELAX`, compressed-instruction relocs, PC-relative widths, and ULEB128 edits. Integration role: basis for generated relocation support. Risk/study note: RISC-V relaxation-heavy toolchains make this file especially important for decoding post-link fixups.
