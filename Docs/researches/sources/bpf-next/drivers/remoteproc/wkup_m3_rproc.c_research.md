# Research: sources/bpf-next/drivers/remoteproc/wkup_m3_rproc.c

Source group: `group-003138-880ae9e01c4a`
Grouped report: `Docs/researches/groups/group-003138-880ae9e01c4a_research.md`

## `sources/bpf-next/drivers/remoteproc/wkup_m3_rproc.c`
- Purpose: remoteproc driver for TI AMx3 wakeup M3. It is much simpler than the R5 drivers: start/stop is basically reset deassert/assert, and firmware memory exposure is limited to two internal regions.
- Important symbols: `struct wkup_m3_mem`, `struct wkup_m3_rproc`, `wkup_m3_rproc_start/stop()`, `wkup_m3_rproc_da_to_va()`, and `wkup_m3_rproc_probe()`. `WKUPM3_MEM_MAX` is fixed at two regions: `"umem"` then `"dmem"`.
- Dependencies/config: DT provides `ti,pm-firmware` and named MMIO resources `umem`/`dmem`; optional reset controller `"rstctrl"` or legacy platform data callbacks (`assert_reset`, `deassert_reset`, `reset_name`). Runtime PM is required during probe.
- Integration role: allocates one read-only, non-autoboot `rproc`, maps the memory windows, computes device addresses relative to `umem`, and registers the processor with remoteproc.
- Risks/study notes: fallback to platform data shows this driver still spans old and new integration styles. Device-address calculation depends on `umem` being processed first. `sysfs_read_only = true` suggests intended control is constrained, likely because this processor is tightly coupled to PM/firmware behavior.
