# Research: sources/bpf-next/drivers/pmdomain/ti/omap_prm.c

Source group: `group-003098-0dba151fa47d`
Grouped report: `Docs/researches/groups/group-003098-0dba151fa47d_research.md`

## `sources/bpf-next/drivers/pmdomain/ti/omap_prm.c`
Purpose: large OMAP/DRA/AMx PRM driver combining genpd power-state control and reset-controller support. Important symbols: SoC-specific `omap_prm_data[]` tables, capability maps like `omap_prm_all`/`omap_prm_nooff`, domain hooks `omap_prm_domain_power_on/off()`, attach logic that conditionally adds `pm_clk` for `simple-pm-bus`, and reset ops around `omap_reset_{assert,deassert,status}()`. Dependencies/integration: probe chooses one table entry by MMIO base address, optionally registers a simple genpd provider when `#power-domain-cells` exists, and separately registers reset lines from `rstmap` using TI platform `clkdm_*` callbacks. Risks/study notes: `omap_prm_domain_power_off()` logs transition timeout but still returns `0`, masking failures; `omap_prm_domain_init()` does an `of_node_put(dev->of_node)` on a live node pointer, which is unusual ownership-wise and worth checking against caller expectations.
