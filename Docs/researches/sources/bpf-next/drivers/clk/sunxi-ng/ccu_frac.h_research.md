# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_frac.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_frac.h`
Purpose: structure and prototype header for fractional-rate support. Important symbols/config: `struct ccu_frac_internal`, `_SUNXI_CCU_FRAC()` initializer, and exported helpers. Dependencies/integration: embedded into `struct ccu_mult` and `struct ccu_nm`. Risks/study notes: the abstraction is intentionally narrow; only two selectable fractional outputs are modeled.
