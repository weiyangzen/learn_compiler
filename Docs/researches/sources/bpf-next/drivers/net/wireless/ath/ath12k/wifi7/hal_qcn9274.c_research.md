# Research: sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.c

Source group: `group-002743-6699caecb232`
Grouped report: `Docs/researches/groups/group-002743-6699caecb232_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/ath12k/wifi7/hal_qcn9274.c`
- Purpose: QCN9274/IPQ5332/IPQ5424-specific HAL backend. It defines the base SRNG configuration template, multiple `ath12k_hw_regs` tables, RX-descriptor helpers for the compact QCN9274 format, chip HAL parameters, and the `hal_qcn9274_ops` dispatch table.
- Important symbols/configuration: `hw_srng_config_template[]` is the core ring taxonomy for this backend. `ath12k_hal_srng_create_config_qcn9274()` fills in actual register base/stride values using `hal->regs`. Register tables `qcn9274_v1_regs`, `qcn9274_v2_regs`, `ipq5332_regs`, and `ipq5424_regs` encode SoC revisions. `ath12k_hw_hal_params_qcn9274` and `_ipq5332` carry RX buffer RBM and WBM cookie-conversion enable bits.
- Dependencies: depends on descriptor layouts from `hal_desc.h`, local macros from `wifi7/hal.h`, and shared helper logic in `hal.c`/`hal_rx.c`. The ops table stitches those common helpers to the QCN9274-specific RX descriptor accessors and TLV64 REO format.
- Integration role: this is the main Wi-Fi 7 backend for QCN9274-class hardware and also for the IPQ53xx/IPQ54xx variants in this subset. It provides both the runtime ops and the static register metadata needed by the common code.
- Risks: some ring categories in `hw_srng_config_template` are placeholders or host-inaccessible by comment, so “unsupported/zeroed by design” must not be mistaken for missing implementation. The SoC register tables do not all populate the same fields; feature code must know which registers are optional. RX descriptor parsing is duplicated across many helpers, which increases maintenance cost when hardware layouts evolve.
- Study notes: the best entry points are `hw_srng_config_template[]`, then `ath12k_hal_srng_create_config_qcn9274()`, then `hal_qcn9274_ops`. After that, compare the register tables to see what changed across QCN9274 v1/v2 and IPQ variants.
