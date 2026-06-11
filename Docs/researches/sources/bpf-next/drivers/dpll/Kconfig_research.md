# Research: sources/bpf-next/drivers/dpll/Kconfig

Source group: `group-001276-2ba960de1bc0`
Grouped report: `Docs/researches/groups/group-001276-2ba960de1bc0_research.md`

## `sources/bpf-next/drivers/dpll/Kconfig`
Purpose: build-time configuration entry point for the DPLL subsystem and its drivers.

Important symbols/configuration:
- `CONFIG_DPLL` is the base boolean that enables the subsystem.
- `CONFIG_DPLL_REFCNT_TRACKER` is an optional debug feature gated by `DEBUG_KERNEL && STACKTRACE_SUPPORT && DPLL`; it selects `REF_TRACKER`.
- It sources the vendor-specific subtree `drivers/dpll/zl3073x/Kconfig`.

Dependencies/integration:
- The refcount tracker option directly matches conditional code in `dpll_core.c` around `CONFIG_DPLL_REFCNT_TRACKER`.
- The menu structure makes DPLL a standalone driver family rather than a hidden library.

Risks:
- `CONFIG_DPLL` has no prompt here, so enablement likely comes transitively from elsewhere; readers should verify who selects it.
- Debug tracker adds stack-trace bookkeeping and debugfs exposure, which is useful for leaks/UAF analysis but adds overhead.

Study notes:
- This file is mainly relevant for understanding why ref-tracker code compiles in/out and where driver-specific DPLL implementations plug in.
