# Research: sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkm.c

Source group: `group-001189-cb04468c7e98`
Grouped report: `Docs/researches/groups/group-001189-cb04468c7e98_research.md`

## `sources/bpf-next/drivers/clk/sunxi-ng/ccu_nkm.c`
Purpose: ops for `parent * N * K / M` clocks, with optional mux and validity constraints. Important symbols/config: `ccu_nkm_is_valid_rate()` enforces `max_m_n_ratio` and `min_parent_m_ratio`; `ccu_nkm_find_best_with_parent_adj()` can retune the parent when allowed; standard ops delegate parent selection through mux helpers. Dependencies/integration: used by PLLs that need both multiply and divide terms with possible parent cooperation. Risks/study notes: constraint fields are powerful but easy to overlook because they are not encoded in the macro names.
