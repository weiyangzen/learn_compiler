# Research: sources/bpf-next/drivers/platform/x86/mxm-wmi.c

Source group: `group-003090-eee103824d27`
Grouped report: `Docs/researches/groups/group-003090-eee103824d27_research.md`

## `sources/bpf-next/drivers/platform/x86/mxm-wmi.c`
- Purpose: Tiny helper driver exposing MXM WMI calls for GPU mux-related firmware methods.
- Important symbols: `MXM_WMMX_GUID`, function IDs `MXDS` and `MXMX`, `mxm_wmi_call_mxds()`, `mxm_wmi_call_mxmx()`, `mxm_wmi_supported()`.
- Dependencies/integration: Uses raw `wmi_evaluate_method()` and exports GPL symbols for other kernel code.
- Behavior details: Builds a simple three-`u32` argument block and passes `adapter` as the WMI method selector.
- Risks: Very little validation and uses `printk()` directly. Return values are ACPI status codes on failure rather than normalized Linux errno values.
- Study notes: This file is essentially a firmware call wrapper, not a standalone feature implementation.
