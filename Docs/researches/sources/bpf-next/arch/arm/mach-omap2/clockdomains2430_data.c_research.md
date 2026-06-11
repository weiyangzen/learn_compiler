# Research: sources/bpf-next/arch/arm/mach-omap2/clockdomains2430_data.c

Source group: `group-000702-bd5e370f3ccb`
Grouped report: `Docs/researches/groups/group-000702-bd5e370f3ccb_research.md`

## `sources/bpf-next/arch/arm/mach-omap2/clockdomains2430_data.c`
Equivalent static inventory for OMAP2430, adding `mdm_clkdm` and 2430-specific wakeup topology (`core_2430_wkdeps`, `mpu_2430_wkdeps`, `mdm_2430_wkdeps`). It still uses `omap2_clkdm_operations` and the same init sequence as 2420, but with different `dep_bit` and `AUTOSTATE` selections. Study note: comments explicitly call out shared dep bits for `core_l3`/`core_l4` as a potential usecounting problem, so the data layout already documents a hardware-model limitation.
