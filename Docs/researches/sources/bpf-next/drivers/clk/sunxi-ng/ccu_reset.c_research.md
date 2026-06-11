# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_reset.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_reset.c`
Purpose: shared reset-controller implementation for CCU register blocks. Important symbols/config: assert clears the hardware bit, deassert sets it, `reset()` performs a 10 µs pulse, and `status()` inverts hardware polarity for the reset API. Dependencies/integration: wired into each registered `sunxi_ccu_desc` by `ccu_common.c`. Risks/study notes: hardware reset polarity is opposite the generic reset-controller convention, so status/assert/deassert behavior is easy to misread.
