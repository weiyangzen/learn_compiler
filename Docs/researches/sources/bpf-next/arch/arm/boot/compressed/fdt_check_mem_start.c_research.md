# Research: sources/bpf-next/arch/arm/boot/compressed/fdt_check_mem_start.c

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/fdt_check_mem_start.c`
- Purpose: validates or overrides the traditional `AUTO_ZRELADDR`-derived RAM base using FDT memory descriptions.
- Important symbols/config: `fdt_check_mem_start()`, `get_prop()`, `get_cells()`, `get_val()`, and use of `/chosen/linux,usable-memory-range`, `linux,usable-memory`, and `reg`.
- Dependencies/integration: called from `head.S` before finalizing `r4` when `CONFIG_AUTO_ZRELADDR` and `CONFIG_USE_OF` are enabled.
- Risks/study notes: only handles up to two address/size cells; if the DT memory map disagrees with PC-masking, it rounds the chosen base up to 2 MiB to preserve phys/virt patching assumptions.
