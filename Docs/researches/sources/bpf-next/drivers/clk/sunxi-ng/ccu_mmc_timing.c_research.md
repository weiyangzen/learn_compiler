# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mmc_timing.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mmc_timing.c`
Purpose: public API for switching/querying MMC timing mode on clocks that support the post-divider timing bit. Important symbols/config: `sunxi_ccu_set_mmc_timing_mode()` and `sunxi_ccu_get_mmc_timing_mode()` toggle/read `CCU_MMC_NEW_TIMING_MODE` after checking `CCU_FEATURE_MMC_TIMING_SWITCH`. Dependencies/integration: complements the special `ccu_mp_mmc_ops` logic in `ccu_mp.c`; exported via `<linux/clk/sunxi-ng.h>`. Risks/study notes: only supported clocks expose this capability, so callers must handle `-ENOTSUPP`.
