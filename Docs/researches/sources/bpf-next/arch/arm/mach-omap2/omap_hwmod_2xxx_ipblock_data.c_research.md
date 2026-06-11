# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_ipblock_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2xxx_ipblock_data.c`
- Purpose: generic OMAP2xxx IP block instances and their class/sysconfig templates, covering timers, watchdog, GPIO, UART, DSS pieces, McSPI, GPMC, RNG, SHAM, AES, and core buses.
- Important symbols: common classes like `omap2xxx_timer_hwmod_class`, `omap2xxx_wd_timer_hwmod_class`, `omap2xxx_gpio_hwmod_class`, `omap2xxx_mcspi_class`; instantiated modules such as `omap2xxx_timer3`..`timer12`, `omap2xxx_uart1`..`uart3`, `omap2xxx_dss_*`, `omap2xxx_gpmc_hwmod`, `omap2xxx_rng_hwmod`.
- Dependencies: `omap_hwmod_common_data.h` for shared class bits and DSS device attributes, 24xx CM/PRM bit definitions, watchdog reset/disable helpers.
- Integration role: serves as the reusable base layer consumed by both 2420 and 2430 SoC manifests; SoC-local files mostly add missing peripherals plus OCP links to these common module objects.
- Risks: multiple modules depend on quirks encoded in flags rather than code, e.g. `HWMOD_SET_DEFAULT_CLOCKACT`, `HWMOD_INIT_NO_RESET` on RNG, `HWMOD_CONTROL_OPT_CLKS_IN_RESET` on DSS/GPIO. UART debug flags are compile-time configuration dependent and change early boot reset/idle behavior.
- Study notes: this file shows the pattern for “instance data”: `main_clk`, `prcm.omap2` register metadata, optional clocks, and class pointer are sufficient for the hwmod core to perform most lifecycle work.
