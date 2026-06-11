# Research: sources/bpf-next/drivers/clk/qcom/common.h

Source group: `group-001125-8b5e0e8fc3f3`
Grouped report: `Docs/researches/groups/group-001125-8b5e0e8fc3f3_research.md`

## `sources/bpf-next/drivers/clk/qcom/common.h`
Purpose: public internal header for Qualcomm clock-controller drivers. It defines the descriptor/data structures consumed by `common.c` and exposes helper prototypes used across SoC-specific clock drivers.

Important symbols/configuration:
- PLL FSM bit definitions: `PLL_LOCK_COUNT_SHIFT/MASK`, `PLL_BIAS_COUNT_SHIFT/MASK`, `PLL_VOTE_FSM_ENA`, `PLL_VOTE_FSM_RESET`.
- `struct qcom_icc_hws_data` ties a clock ID to interconnect master/slave IDs.
- `struct qcom_cc_driver_data` describes optional pre-probe PLLs, critical CBCR registers, DFS RCGs, and a custom register-configuration hook.
- `struct qcom_cc_desc` is the central per-driver descriptor: regmap config, register-backed clocks, resets, GDSCs, raw `clk_hw`s, ICC metadata, RPM usage flag, driver-private setup data.
- `struct parent_map` is the source-selector mapping abstraction used by RCG-based drivers.

Dependencies/integration:
- Used by SoC clock drivers and `common.c`; references types from regmap, reset, clock, and GDSC code.
- Declares the helper APIs (`qcom_cc_probe*`, `qcom_find_freq*`, `qcom_pll_set_fsm_mode`, board-clock registration).

Risks:
- This header declares `struct freq_multi_tbl` in prototypes but only forward-declares `struct freq_tbl`; consumers must get the other type from other headers.
- The descriptor is broad and optional-field-heavy; misinitialized counts or arrays would surface only at runtime.

Study notes:
- `qcom_cc_desc` is the contract to understand before reading any SoC-specific CC driver.
- The `use_rpm` flag is notable because it affects probe-time runtime PM behavior in `common.c`.
