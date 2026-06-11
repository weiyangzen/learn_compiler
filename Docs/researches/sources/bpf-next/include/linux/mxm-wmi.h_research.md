# Research: sources/bpf-next/include/linux/mxm-wmi.h

Source group: `group-003790-cd1ccd17387c`
Grouped report: `Docs/researches/groups/group-003790-cd1ccd17387c_research.md`

## `sources/bpf-next/include/linux/mxm-wmi.h`
- Purpose: small interface for MXM WMI GPU adapter control/query calls.
- Important symbols: adapter constants (`MXM_MXDS_ADAPTER_*`) and functions `mxm_wmi_call_mxds()`, `mxm_wmi_call_mxmx()`, `mxm_wmi_supported()`.
- Dependencies/integration: consumer code uses this header as a feature probe and call surface into the MXM WMI driver.
- Risks/study notes: both discrete adapter constants are `0x0`, so caller intent must come from the specific API used, not the constant value alone.
