# Research: sources/bpf-next/drivers/media/platform/ti/vpe/csc.h

Source group: `group-002222-bfb945dd41b3`
Grouped report: `Docs/researches/groups/group-002222-bfb945dd41b3_research.md`

## `sources/bpf-next/drivers/media/platform/ti/vpe/csc.h`
Purpose: register definitions and public API for the CSC helper library.

Important symbols/configuration: `CSC_CSC00`..`CSC_CSC05` offsets, coefficient masks/shifts, `CSC_BYPASS`, `struct csc_data`, and public helpers `csc_dump_regs()`, `csc_set_coeff_bypass()`, `csc_set_coeff()`, `csc_create()`.

Dependencies: platform-device and resource types via forward usage in the struct and function signatures.

Integration role: shared hardware description for any TI driver using this CSC block, separating register layout from policy code in `csc.c`.

Risks: masks/shifts encode hardware ABI directly; any mismatch with packing in `csc_set_coeff()` would corrupt output. No abstraction exists for endian/packing beyond raw bit macros.

Study notes: keep this open while reading `csc.c`; the six 32-bit shadow words are just packed pairs from the 12-coefficient table.
