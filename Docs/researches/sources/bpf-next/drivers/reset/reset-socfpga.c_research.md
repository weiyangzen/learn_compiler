# Research: sources/bpf-next/drivers/reset/reset-socfpga.c

Source group: `group-003140-efd19f78be2b`
Grouped report: `Docs/researches/groups/group-003140-efd19f78be2b_research.md`

## `sources/bpf-next/drivers/reset/reset-socfpga.c`
- Purpose: early-init SoCFPGA reset registration for reset managers that must exist before normal platform driver probe, plus a dummy platform driver to satisfy device-link expectations later.
- Key symbols: `a10_reset_init()` manually reserves MMIO, maps it, offsets to module reset register (`altr,modrst-offset`, default `0x10`), and registers `reset_simple_ops`; `socfpga_reset_init()` scans matching DT nodes during init.
- Dependencies/integration: uses raw `request_mem_region()/ioremap()` and non-devm `reset_controller_register()` because it runs before regular driver model setup; later `reset_socfpga_driver` probe is intentionally empty.
- Risks/study notes: resource leak/error path is asymmetric (`ioremap` failure releases region, but successful registration never frees manual allocations); early init bypasses managed lifetimes by design.
