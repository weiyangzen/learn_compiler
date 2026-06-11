# Research: sources/bpf-next/drivers/soc/ti/pruss.c

Source group: `group-003296-90ae51432727`
Grouped report: `Docs/researches/groups/group-003296-90ae51432727_research.md`

## `sources/bpf-next/drivers/soc/ti/pruss.c`
- Purpose: PRUSS/PRU-ICSS subsystem driver exposing PRUSS handle lookup, memory-region reservation, PRUSS CFG register helpers, and clock-mux provider setup.
- Important symbols: `pruss_get()/put()`, `pruss_request_mem_region()/release_mem_region()`, `pruss_cfg_get_gpmux()/set_gpmux()`, `pruss_cfg_gpimode()`, `pruss_cfg_miirt_enable()`, `pruss_cfg_xfr_enable()`, `pruss_probe()`.
- Dependencies/integration: relies on child DT nodes `memories`, `cfg`, and `cfg/clocks`; registers child devices via `devm_of_platform_populate()`; uses regmap for CFG access and exports APIs for PRU remoteproc clients.
- Risks: memory reservation is cooperative and pointer-based, so clients must release exactly the region they acquired; clock-mux registration is DT-layout-sensitive and SoC-specific via match data flags.
- Study notes: this file is subsystem glue rather than PRU execution logic; remoteproc instances sit below PRUSS, and external clients obtain the parent PRUSS through `pruss_get()`.
