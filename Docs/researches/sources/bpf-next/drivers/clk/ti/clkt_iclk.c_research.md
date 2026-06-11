# Research: sources/bpf-next/drivers/clk/ti/clkt_iclk.c

Source group: `group-001194-5f615f852d53`
Grouped report: `Docs/researches/groups/group-001194-5f615f852d53_research.md`

## `sources/bpf-next/drivers/clk/ti/clkt_iclk.c`
Purpose: interface-clock-specific helpers for classic OMAP ICLK blocks. It implements autoidle allow/deny by XORing from `CM_ICLKEN` to `CM_AUTOIDLE`, plus a custom `find_idlest` for OMAP2430 I2CHS where IDLEST is not in the default companion register. Integration role: exposes `clkhwops_iclk`, `clkhwops_iclk_wait`, and `clkhwops_omap2430_i2chs_wait`, which `interface.c` and some gate/composite registrations bind into `clk_hw_omap` instances. Dependencies are minimal: shared TI low-level ops and default IDLEST helpers from `clkt_dflt.c`. Risks/study notes: register offset XOR tricks assume stable CM layout; if reused on a block with different register spacing, idle handling breaks silently.
