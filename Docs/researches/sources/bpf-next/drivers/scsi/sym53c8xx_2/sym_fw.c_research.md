# Research: sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.c

Source group: `group-003281-94c49fdd3b8f`
Grouped report: `Docs/researches/groups/group-003281-94c49fdd3b8f_research.md`

## `sources/bpf-next/drivers/scsi/sym53c8xx_2/sym_fw.c`
Purpose: firmware selection, setup, patching, and relocation logic for the SYM53C8XX driver’s on-chip/main-memory SCRIPTS programs.

Important symbols/configuration: includes firmware templates from `sym_fw1.h` and `sym_fw2.h`, materializes offset tables (`sym_fw1a_ofs`, `sym_fw2b_ofs`, etc.), and defines per-firmware setup/patch hooks (`sym_fw1_setup/patch`, `sym_fw2_setup/patch`). Public entry points in the visible file are `sym_find_firmware()` and `sym_fw_bind_script()`.

Dependencies/integration: depends on `sym_glue.h` plus types/macros from `sym_fw.h` and `sym_defs.h`; patch logic reaches into `struct sym_hcb`, PCI device ID/revision, and feature bits. Integration flow is: choose firmware based on chip features, fill variable SG move tables, compute script bus addresses, patch hardware/runtime-specific instructions, then relocate all script references.

Relocation notes: `sym_fw_bind_script()` walks raw script dwords, scriptifies opcodes with `cpu_to_scr()`, recognizes address-bearing instructions, and rewrites tagged relocations (`RELOC_REGISTER`, `RELOC_LABEL_A/B`, `RELOC_SOFTC`) into runtime bus/MMIO addresses. `SCR_DATA_ZERO` marks reserved data slots rather than executable instructions.

Risks: relocation/parser logic is inherently brittle; unrecognized opcodes or wrong length bookkeeping cause runtime failure or `panic()`. Patch routines conditionally nop out instructions based on chip features and specific PCI revisions, so firmware behavior is hardware-stepping-sensitive.

Study notes: read `sym_fw.h` and `sym_defs.h` first. Then follow `sym_find_firmware()` -> `sym_fw*_setup()` -> `sym_fw*_patch()` -> `sym_fw_bind_script()`.
