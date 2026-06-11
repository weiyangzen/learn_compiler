# Research: sources/bpf-next/drivers/dpll/zl3073x/dpll.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/dpll.c`
Purpose: DPLL-subsystem adapter for ZL3073x channels and pins, mapping hardware state and controls onto `struct dpll_device_ops` and `struct dpll_pin_ops`. Important symbols: `struct zl3073x_dpll_pin`, input/output pin ops tables, device ops table, registration helpers, change detection in `zl3073x_dpll_changes_check()`, and mode/state/frequency/esync/ref-sync/phase operations. Integration: depends on cached state from `ref/chan/out/synth`, firmware node-derived properties from `prop`, and kernel DPLL core registration APIs; main risks are semantic mismatches between hardware modes and generic DPLL model, cross-pin/output arithmetic edge cases, and periodic notification noise or missed changes due to cached comparison logic.
