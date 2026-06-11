# Research: sources/bpf-next/arch/arm/mach-mxs/mach-mxs.c

Source group: `group-000700-3c22856cfd09`
Grouped report: `Docs/researches/groups/group-000700-3c22856cfd09_research.md`

## `sources/bpf-next/arch/arm/mach-mxs/mach-mxs.c`
Purpose: main DT machine/init code for i.MX23/i.MX28 boards. Important symbols: OCOTP reader/cache (`mxs_get_ocotp()`), MAC fixup helper `update_fec_mac_prop()`, board-specific init hooks (`imx28_evk_init`, `apx4devkit_init`, etc.), SoC/revision discovery via DIGCTL, restart setup `mxs_restart_init()`, and `DT_MACHINE_START(MXS, ...)`. Dependencies: OF, clocks, GPIO, PHY fixups, `soc_device`, SPI/I2C/platform population, PM late init. Integration role: identifies the SoC, registers soc-bus metadata and serials, applies board quirks, populates DT devices, and installs reboot support. Risks/study notes: OCOTP/DIGCTL helpers use cached global state and weak cleanup, several paths dereference MMIO mappings without robust null checks, and MAC fixup assumes OCOTP data exists.
