# Research: sources/bpf-next/drivers/clk/tegra/clk-tegra210-emc.c

Source group: `group-001192-b3b382e4df10`
Grouped report: `Docs/researches/groups/group-001192-b3b382e4df10_research.md`

## `sources/bpf-next/drivers/clk/tegra/clk-tegra210-emc.c`
- Purpose: Implements the Tegra210 EMC clock as a custom CCF clock whose rate changes are mediated by an external EMC timing provider.
- Important symbols/config:
  - `struct tegra210_clk_emc` stores the hardware clock, CAR register base, provider, and parent handles.
  - `CLK_SOURCE_EMC` fields define parent source, same-frequency flag, and divider encoding.
  - `tegra210_clk_emc_ops` provides `.get_parent`, `.recalc_rate`, `.determine_rate`, `.set_rate`.
  - Provider attachment API: `tegra210_clk_emc_attach()` / `tegra210_clk_emc_detach()`.
- Dependencies:
  - Common clock framework.
  - External `struct tegra210_clk_emc_provider` with `configs[]`, `num_configs`, `set_rate()`, `owner`, and `dev`.
  - Parent clock names are hardcoded (`pll_m`, `pll_c`, `pll_p`, `clk_m`, `pll_m_ud`, `pll_mb_ud`, `pll_mb`, `pll_p_ud`).
- Integration role:
  - `tegra210_clk_register_emc()` creates the `emc` clock object with 8 possible parents and `CLK_IS_CRITICAL | CLK_GET_RATE_NOCACHE`.
  - The provider later attaches timing tables; until then `determine_rate()` degrades to current rate and `set_rate()` rejects changes.
  - `set_rate()` can temporarily switch to an alternate parent if the current parent must change rate and cannot be modified in place safely.
- Risks:
  - Parent selection and rate matching depend on provider config correctness; invalid divider parity, ambiguous MC/EMC ratio, or mismatched fixed-parent rates cause attach failure.
  - `tegra210_clk_emc_find_parent()` resolves parents by name through `__clk_lookup()` every time; comments note missing cache.
  - `set_rate()` mutates `config->value` in place when changing source bits, so provider-owned config tables are treated as writable state.
  - Error handling around parent enable/disable is careful but still sensitive to partially switched states if provider `set_rate()` side effects are not atomic.
- Study notes:
  - `recalc_rate()` explicitly ignores CCF’s cached `parent_rate` and re-reads the live parent because EMC rate changes can also reparent.
  - For PLLM/PLLM_UD parents, attach computes `parent_rate` from requested EMC rate plus divider; for other parents it requires an exact pre-existing parent rate.
  - This file is a narrow bridge between generic CCF and board/firmware-specific EMC timing logic.
