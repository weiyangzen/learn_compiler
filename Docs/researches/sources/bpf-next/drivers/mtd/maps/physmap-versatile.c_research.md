# Research: sources/bpf-next/drivers/mtd/maps/physmap-versatile.c

Source group: `group-002332-287ca1e5bf55`
Grouped report: `Docs/researches/groups/group-002332-287ca1e5bf55_research.md`

## `sources/bpf-next/drivers/mtd/maps/physmap-versatile.c`
- Versatile/Integrator/RealView physmap add-on focused on flash write-protect and VPP control via syscon/EBI registers. Important pieces are the `versatile_flashprot` enum, syscon match table, `ap_flash_init()`, and the per-platform `*_set_vpp()` callbacks.
- It depends on OF syscon lookup, optional EBI register access, and generic physmap passing in a `map_info`. Study note: like the Gemini helper, it uses shared static state (`syscon_regmap`, `versatile_flashprot`) across instances.
