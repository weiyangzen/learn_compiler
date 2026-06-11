# Research: sources/bpf-next/drivers/clk/rockchip/rst-rk3588.c

Source group: `group-001170-978eda6c6c4d`
Grouped report: `Docs/researches/groups/group-001170-978eda6c6c4d_research.md`

## `sources/bpf-next/drivers/clk/rockchip/rst-rk3588.c`
Purpose: RK3588 reset lookup table spanning the main CRU and auxiliary PHP/secure/PMU1 CRUs.

- Important symbols: `RK3588_*_RESET_OFFSET()` macros, `rk3588_register_offset[]`, and `rk3588_rst_init()`.
- Dependencies: RK3588 reset bindings and the generic soft-reset backend.
- Integration role: provides the reset-controller mapping for a very large SoC with many graphics/media/IO/security domains.
- Risks: several entries are annotated `// missing in TRM`, which signals deliberate reliance on extra knowledge outside the public register comments. That increases maintenance risk and makes binding/TRM drift harder to audit. Sparse designated-array caveats still apply.
- Study notes: the file doubles as a subsystem inventory for RK3588; the breadth of resets explains why a lookup-table approach is used instead of a simple contiguous bank model.
