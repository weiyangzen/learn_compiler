# Research: sources/bpf-next/arch/um/kernel/dtb.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/kernel/dtb.c`
- Purpose: device-tree blob loader for UML.
- Important symbols: `dtb` setup variable, `uml_dtb_init()`, `uml_dtb_setup()`.
- Dependencies/integration: uses `uml_load_file()`, FDT early-scan helpers, and `memblock_free()` for invalid blobs.
- Risks/study notes: if `early_init_dt_scan()` fails, the loaded area is explicitly freed and boot continues without that DTB.
