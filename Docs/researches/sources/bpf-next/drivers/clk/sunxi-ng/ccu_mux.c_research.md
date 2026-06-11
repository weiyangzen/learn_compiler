# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_mux.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_mux.c`
Purpose: generic mux ops plus predivider handling, multi-parent rate negotiation, key-field/update-bit writes, and mux notifier support. Important symbols/config: `ccu_mux_get_prediv()`, `ccu_mux_helper_determine_rate()`, `ccu_mux_helper_set_parent()`, standard `ccu_mux_ops`, and notifier registration used to temporarily bypass unstable PLL parents. Dependencies/integration: foundational for any CCU clock with multiple parents or parent-specific predividers; notifier path is used explicitly by the F1C100s CPU clock flow. Risks/study notes: table-based mux values can differ from logical parent indices, and `CCU_FEATURE_KEY_FIELD` implies writes need a magic key value even though reads return zero.
