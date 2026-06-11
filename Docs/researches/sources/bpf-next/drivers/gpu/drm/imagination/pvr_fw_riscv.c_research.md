# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_riscv.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_riscv.c`
- Purpose: RISC-V-specific firmware backend for heap sizing, shared VM mapping, boot remap register setup, ELF-based image loading, and boot-data patch-up for optional coremem sections.
- Important symbols/configuration: `ROGUE_FW_HEAP_RISCV_SHIFT`, `ROGUE_FW_HEAP_RISCV_SIZE`, `struct rogue_riscv_fw_boot_data`, `pvr_riscv_wrapper_init()`, `pvr_riscv_fw_process()`, `pvr_riscv_get_fw_addr_with_offset()`, `pvr_fw_defs_riscv`.
- Dependencies: uses generic ELF loader, shared VM mapping helpers, FW object GPU/FW address helpers, and RISC-V CR macros.
- Integration role: much lighter than MIPS/META. It loads ELF segments, writes coremem object addresses/sizes into the FW data block, and programs region remaps for bootloader code/data.
- Risks: assumes the FW data block begins with `struct rogue_riscv_fw_boot_data`; cacheability is address-encoded, so incorrect region base selection would silently mis-map cached vs uncached data.
- Study notes: compare with META/MIPS to see the architecture abstraction in practice: shared generic loader, but different `wrapper_init`, address encoding, and boot metadata handling.
