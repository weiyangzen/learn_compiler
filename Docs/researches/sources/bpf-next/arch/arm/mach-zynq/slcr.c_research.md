# Research: sources/bpf-next/arch/arm/mach-zynq/slcr.c

Source group: `group-000712-e45e75d07c43`
Grouped report: `Docs/researches/groups/group-000712-e45e75d07c43_research.md`

## `sources/bpf-next/arch/arm/mach-zynq/slcr.c`
- Purpose: Zynq SLCR access layer, restart handler, CPU start/stop/state helpers, and early SLCR init/unlock.
- Important symbols: `zynq_slcr_base`, `zynq_slcr_regmap`, `zynq_slcr_get_device_id()`, `zynq_slcr_cpu_start()`, `zynq_slcr_cpu_stop()`, `zynq_slcr_cpu_state_read()/write()`, restart notifier `zynq_slcr_restart_nb`, and `zynq_early_slcr_init()`.
- Dependencies/integration: uses OF iomap plus syscon regmap lookup for `"xlnx,zynq-slcr"`, registers restart handler, and applies the documented `SLCR_L2C_RAM` advisory workaround.
- Risks/study notes: early init `BUG()`s if the SLCR node or mapping is missing; CPU liveness state is encoded into top bits of `SLCR_REBOOT_STATUS`, so other firmware/software touching that register could interfere.
