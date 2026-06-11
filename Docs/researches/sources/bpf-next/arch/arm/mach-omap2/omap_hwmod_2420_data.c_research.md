# Research: sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2420_data.c

Source group: `group-000704-b6b8cd4d96cd`
Grouped report: `Docs/researches/groups/group-000704-b6b8cd4d96cd_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_hwmod_2420_data.c`
- Purpose: OMAP2420-specific hwmod inventory and connectivity table. It instantiates module records, class/sysconfig templates where needed, and the OCP link array passed to `omap_hwmod_register_links()`.
- Important symbols: module instances such as `omap2420_iva_hwmod`, `omap2420_dsp_hwmod`, `omap2420_i2c1_hwmod`, `omap2420_msdi1_hwmod`; shared class templates like `i2c_class`, `omap2420_msdi_hwmod_class`; final manifest `omap2420_hwmod_ocp_ifs[]`.
- Dependencies: common OMAP2 interconnect/IP-block data from `l3_2xxx.h`, `l4_2xxx.h`, `omap_hwmod_common_data.h`; peripheral reset helpers from `i2c.h`, `mmc.h`, `wd_timer.h`; register bit macros from `cm-regbits-24xx.h` and `prm-regbits-24xx.h`.
- Integration role: supplies the SoC-local layer above the generic hwmod core, wiring OMAP2420 clocks/PRCM offsets and link topology into the common lifecycle engine.
- Risks: several modules rely on quirks/flags rather than generic handling, e.g. `HWMOD_BLOCK_WFI` for `i2c1`, `HWMOD_16BIT_REG` for I2C/MSDI, and `OCPIF_SWSUP_IDLE` on `hdq1w`. Incorrect link ordering or missing OCP interfaces would prevent core registration/setup.
- Study notes: this file is mostly declarative. The important thing to trace is how each `main_clk`, `prcm.omap2.*`, and link `.clk/.user/.flags` entry feeds core behaviors in `omap_hwmod.c`.
