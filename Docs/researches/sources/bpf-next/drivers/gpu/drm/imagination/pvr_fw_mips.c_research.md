# Research: sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.c

Source group: `group-001697-ef3c2a5b58fc`
Grouped report: `Docs/researches/groups/group-001697-ef3c2a5b58fc_research.md`

## `sources/bpf-next/drivers/gpu/drm/imagination/pvr_fw_mips.c`
- Purpose: MIPS-specific firmware backend covering heap sizing, VM init/fini, ELF-based FW population, boot data patch-up, wrapper/remap programming, and FW address encoding.
- Important symbols/configuration: `ROGUE_FW_HEAP_MIPS_BASE`, `ROGUE_FW_HEAP_MIPS_SHIFT`, `ROGUE_FW_HEAP_MIPS_RESERVED_SIZE`, `pvr_mips_fw_process()`, `pvr_mips_wrapper_init()`, `pvr_mips_get_fw_addr_with_offset()`, `pvr_fw_defs_mips`.
- Dependencies: uses generic ELF loader (`pvr_fw_process_elf_command_stream()`), MIPS-specific boot data/layout constants, MIPS VM helpers, DMA-address extraction from FW GEM objects, and feature/quirk queries.
- Integration role: after generic section loading, it patches the boot data block with stack physical address, register base, and page-table DMA addresses, then programs hardware remap registers so the MIPS FW sees its boot code/data/exceptions at expected addresses.
- Risks: strong dependence on exact firmware layout entries (`MIPS_BOOT_CODE`, `MIPS_BOOT_DATA`, `MIPS_EXCEPTIONS_CODE`, `MIPS_STACK`); wrapper init assumes physical bus width > 32 and has a quirk-specific remap workaround path.
- Study notes: unlike META, MIPS uses fixed data address placement (`has_fixed_data_addr = true`) and processor-specific pagetable state stored in `processor_data.mips_data`.
