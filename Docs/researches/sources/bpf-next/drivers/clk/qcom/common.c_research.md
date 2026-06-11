# Research: sources/bpf-next/drivers/clk/qcom/common.c

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/common.c`
Purpose: shared infrastructure for Qualcomm clock controller drivers. It centralizes regmap mapping, frequency-table lookup helpers, reset/GDSC registration, optional PLL/CBCR preconfiguration, board-clock compatibility shims, and the generic probe path used by SoC-specific CC drivers.

Important symbols/configuration:
- Lookup helpers: `qcom_find_freq()`, `qcom_find_freq_multi()`, `qcom_find_freq_floor()`, `qcom_find_src_index()`, `qcom_find_cfg_index()`.
- `qcom_cc_map()` wraps MMIO resource mapping and regmap creation from a `qcom_cc_desc`.
- `qcom_pll_set_fsm_mode()` programs PLL vote FSM reset/bias/lock fields.
- `_qcom_cc_register_board_clk()` backfills `/clocks/...` entries by registering fixed-rate and optional 1:1 fixed-factor clocks for old DT compatibility.
- `qcom_cc_really_probe()` is the main orchestrator: attach PM domains, optionally runtime-resume RPM-backed blocks, configure PLLs and critical CBCRs, register reset controller, GDSCs, DFS RCGs, `clk_hw`s and `clk_regmap`s, then publish the OF provider and optional interconnect clocks.

Dependencies/integration:
- Pulls in reset, GDSC, regmap-clock, alpha PLL, branch, RCG, and interconnect-clk subsystems.
- Works from `struct qcom_cc_desc` and optional `struct qcom_cc_driver_data`, both defined in `common.h`.
- Many SoC drivers, including the display CC files here, delegate almost all probe work to `qcom_cc_probe()`.

Risks:
- `qcom_cc_clk_hw_get()` returns `NULL` for filtered protected clocks instead of `ERR_PTR(-ENOENT)`, so consumers must tolerate null returns from the provider path.
- Board-clock compatibility code depends on legacy `/clocks` node naming conventions and does silent fallback registration if absent.
- Runtime PM is only balanced via `pm_runtime_put()` on exit from `qcom_cc_really_probe()`; later consumers must manage actual power usage correctly.

Study notes:
- This is the structural hub for the QCOM CC subsystem in this subset.
- The split between `clk_hws` and `clk_regmap` arrays matters: some drivers register pure `clk_hw`s separately from register-backed clocks.
