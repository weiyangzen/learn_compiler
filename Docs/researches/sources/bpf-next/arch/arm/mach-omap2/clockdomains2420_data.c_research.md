# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains2420_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains2420_data.c`
Static OMAP2420 clockdomain inventory plus wakeup-dependency tables; it binds names like `mpu_clkdm`, `core_l3_clkdm`, and `gfx_clkdm` to powerdomains and `clktrctrl_mask` values from `cm-regbits-24xx.h`. Integration is minimal and init-time only: `omap242x_clockdomains_init()` checks `cpu_is_omap242x()`, registers `omap2_clkdm_operations`, loads the table, then runs common clockdomain initialization. Risks/study notes: 24xx has no programmable sleep dependencies, several dependency semantics are documented as TODO, and correctness depends on matching `dep_bit`/register masks with external PRCM headers.
