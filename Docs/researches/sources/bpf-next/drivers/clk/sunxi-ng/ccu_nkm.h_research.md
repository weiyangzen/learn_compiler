# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkm.h

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkm.h`
Purpose: descriptor/macros for N-K-M clocks. Important symbols/config: `struct ccu_nkm`, optional parent mux support, and stored policy fields `max_m_n_ratio` / `min_parent_m_ratio`. Dependencies/integration: instantiated by macro-heavy SoC files and driven by `ccu_nkm_ops`. Risks/study notes: this clock type is richer than the simple macros suggest; policy knobs materially prune the search space.
