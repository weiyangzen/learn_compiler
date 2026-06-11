# Research: sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.h

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/lenovo/wmi-helpers.h`
- Purpose: Public declarations for Lenovo WMI helper routines and common method argument packing.
- Important symbols: `struct wmi_method_args_32` and `lwmi_dev_evaluate_int()`.
- Dependencies/integration: Shared by Lenovo WMI drivers that pass two 32-bit arguments or expect integer results.
- Risks: `wmi_method_args_32` is an ABI shape assumed by firmware-facing callers; field order matters.
- Study notes: Small header, but it standardizes how several Lenovo drivers marshal method payloads.
