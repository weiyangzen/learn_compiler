# Research: sources/bpf-next/arch/powerpc/boot/gamecube-head.S

Source group: `group-000809-9b7378d5f23c`
Grouped report: `Docs/researches/groups/group-000809-9b7378d5f23c_research.md`

## `sources/bpf-next/arch/powerpc/boot/gamecube-head.S`
Purpose: GameCube boot entry that normalizes MMU/BAT/cache state before entering common bootwrapper code. Key symbols: `_zimage_start`, `_mmu_off`, `_mmu_on`; direct SPR writes for BATs/HID0. Dependencies: `ppc_asm.h` and GameCube physical map assumptions. Role: low-level bootstrap ABI for Nintendo firmware/environment. Risks/study: hardcoded BAT mappings and cache control are platform-specific and unsafe outside this memory map.
