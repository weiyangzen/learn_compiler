# Research: sources/bpf-next/drivers/clk/qcom/reset.h

Source group: `group-001161-f85eba8a946b`
Grouped report: `Docs/researches/groups/group-001161-f85eba8a946b_research.md`

## `sources/bpf-next/drivers/clk/qcom/reset.h`
Purpose: Small header defining the QCOM reset-map schema and controller wrapper used by the common reset implementation.

Important symbols/configuration: `struct qcom_reset_map` carries `reg`, `bit`, optional `udelay`, and optional `bitmask`. `struct qcom_reset_controller` bundles the reset map, backing regmap, and embedded `reset_controller_dev`. `to_qcom_reset_controller()` provides the standard container cast, and `qcom_reset_ops` is declared extern.

Dependencies/integration: Consumed by SoC clock-controller source files that publish reset tables, and by `reset.c` which implements the operations.

Risks: The dual `bit`/`bitmask` scheme is flexible but requires callers to populate fields consistently; nothing in the header enforces mutual exclusivity.

Study notes: This header captures the abstraction boundary cleanly: SoC drivers only need to supply tables of offsets/bits, while behavior is centralized in `reset.c`.
