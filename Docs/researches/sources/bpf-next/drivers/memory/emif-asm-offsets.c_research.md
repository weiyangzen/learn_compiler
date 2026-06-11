# Research: sources/bpf-next/drivers/memory/emif-asm-offsets.c

Source group: `group-002274-c2a4194b8879`
Grouped report: `Docs/researches/groups/group-002274-c2a4194b8879_research.md`

## `sources/bpf-next/drivers/memory/emif-asm-offsets.c`
- Purpose: build helper that emits TI EMIF SRAM/assembly offsets by calling `ti_emif_asm_offsets()`.
- Important symbols/config: single `main()` wrapper around the macro/function from `linux/ti-emif-sram.h`.
- Dependencies/integration: not a runtime driver; this is part of build-time ABI generation for low-level PM/assembly code.
- Risks/study notes: any layout changes in SRAM/PM structs must stay synchronized with whatever `ti_emif_asm_offsets()` emits.
