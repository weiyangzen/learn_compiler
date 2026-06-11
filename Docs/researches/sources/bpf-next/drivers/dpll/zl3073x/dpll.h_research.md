# Research: sources/bpf-next/drivers/dpll/zl3073x/dpll.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/dpll.h`
Purpose: type and lifecycle declarations for one ZL3073x channel represented as a DPLL device. Important symbols: `struct zl3073x_dpll` fields for monitoring flags, last lock status, pin list, and deferred change work, plus alloc/register/unregister/check helpers. Integration/risk: callers rely on this object as the per-channel bridge between device-global state and DPLL-core callbacks.
