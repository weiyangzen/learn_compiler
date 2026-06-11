# Research: sources/bpf-next/include/linux/pruss_driver.h

Source group: `group-003803-409e48dcdc53`
Grouped report: `Docs/researches/groups/group-003803-409e48dcdc53_research.md`

## `sources/bpf-next/include/linux/pruss_driver.h`
Purpose: PRU-ICSS subsystem interface for TI PRUSS users. Important symbols are enums for GPI mux/mode, PRU type, memory IDs, `struct pruss_mem_region`, `struct pruss`, and resource/config APIs like `pruss_get()`, `pruss_request_mem_region()`, and `pruss_cfg_*()`, all stubbed to `-EOPNOTSUPP` when `CONFIG_TI_PRUSS` is off. Integration spans remoteproc, regmap, clocks, and PRU memory management; study note is that the header documents SoC-specific mux exceptions and exposes shared-memory ownership via `mem_in_use`.
