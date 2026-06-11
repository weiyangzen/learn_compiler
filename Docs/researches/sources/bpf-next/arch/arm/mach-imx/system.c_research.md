# Research: sources/bpf-next/arch/arm/mach-imx/system.c

Source group: `group-000699-f1966e7fbbeb`
Grouped report: `Docs/researches/groups/group-000699-f1966e7fbbeb_research.md`

## `sources/bpf-next/arch/arm/mach-imx/system.c`
- Reset and L2 setup for i.MX. `mxc_restart()` asserts watchdog reset, with extra writes for i.MX6 erratum `ERR004346`, and falls back to `soft_restart(0)`; `mxc_arch_reset_init()` wires the watchdog base/clock; `imx_init_l2cache()` tunes PL310 prefetch state if the cache is still disabled.
- Dependencies: watchdog clock lookup `imx2-wdt.0`, relaxed MMIO aliases, PL310 register definitions. Study note: restart reliability depends on platform watchdog behavior; cache init only tweaks prefetch, not full controller enable.
