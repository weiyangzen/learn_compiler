# Research: sources/bpf-next/arch/riscv/lib/Makefile

Source group: `group-000861-1ba7c6c90fa6`
Grouped report: `Docs/researches/groups/group-000861-1ba7c6c90fa6_research.md`

## `sources/bpf-next/arch/riscv/lib/Makefile`
- Purpose and integration: build manifest for generic RISC-V lib routines, with feature-gated string, vector-usercopy, cache-block-zero, and 64-bit helper objects.
- Key symbols/config/deps/risks: `CONFIG_MMU`, `CONFIG_RISCV_ISA_V`, `CONFIG_RISCV_ISA_ZICBOZ`, `CONFIG_64BIT`, and KASAN configs decide which optimized implementations are built. Study it alongside the assembly/C helpers to know which fast paths are even reachable in a given kernel.
