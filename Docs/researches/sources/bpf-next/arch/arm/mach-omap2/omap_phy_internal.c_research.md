# Research: sources/bpf-next/arch/arm/mach-omap2/omap_phy_internal.c

Source group: `group-000705-ab009a3f7a84`
Grouped report: `Docs/researches/groups/group-000705-ab009a3f7a84_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/omap_phy_internal.c`
Purpose: early boot quirk for OMAP4430 that powers down the internal MUSB PHY so retention works until the USB driver re-enables it. Core logic is `omap4430_phy_power_down()`, gated by `cpu_is_omap44xx()`, mapping `OMAP443X_SCM_BASE`, writing `PHY_PD` to `CONTROL_DEV_CONF`, then unmapping; it is registered with `omap_early_initcall`. Dependencies are raw MMIO helpers plus `soc.h`/`control.h`; integration role is one-time SoC initialization before regular driver probing. Risk/study note: this touches hardware directly with no readback/handshake, so failure modes are limited to wrong SoC detection or stale register definitions.
