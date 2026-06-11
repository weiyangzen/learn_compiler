# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_common.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_common.c`
Purpose: shared CCU registration/runtime support: lock polling, rate comparison policy, PLL notifier, central clock/reset registration, and managed teardown. Important symbols/config: `ccu_helper_wait_for_lock()`, `ccu_is_better_rate()`, `ccu_pll_notifier_register()`, `sunxi_ccu_probe()`, `devm_sunxi_ccu_probe()`, and `of_sunxi_ccu_probe()`. Dependencies/integration: every `sunxi-ng` CCU driver feeds a `sunxi_ccu_desc` into this layer; it wires per-clock `base` and shared `spinlock`, registers all `clk_hw`s, installs the OF clock provider, and registers the reset controller. Risks/study notes: registration is all-or-nothing with rollback, rate-range constraints are only applied after `clk_hw` registration, and the PLL notifier assumes it is the first notifier so reparenting/gating order is safe.
