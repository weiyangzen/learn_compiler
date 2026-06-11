# Research: sources/bpf-next/drivers/fpga/dfl-fme-region.c

Source group: `group-001301-c6092ad3f847`
Grouped report: `Docs/researches/groups/group-001301-c6092ad3f847_research.md`

## `sources/bpf-next/drivers/fpga/dfl-fme-region.c`
- Purpose: FPGA region driver for DFL FME partial-reconfiguration regions.
- Important symbols: `fme_region_get_bridges()` resolves the single bridge device into the region bridge list; probe fetches the associated manager via `fpga_mgr_get()` and registers a region with `fpga_region_register_full()`.
- Dependencies/integration: consumes `dfl_fme_region_pdata` produced by PR management; region inherits `compat_id` from the manager.
- Risks/study notes: probe defers until the manager exists; remove must both unregister the region and `fpga_mgr_put()` the manager reference.
