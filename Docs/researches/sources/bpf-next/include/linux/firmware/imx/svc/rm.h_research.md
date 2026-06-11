# Research: sources/bpf-next/include/linux/firmware/imx/svc/rm.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/firmware/imx/svc/rm.h`
- Purpose: SCU resource-management service constants and a small public query API.
- Important symbols: `enum imx_sc_rm_func`, `imx_sc_rm_is_resource_owned()`, `imx_sc_rm_get_resource_owner()`.
- Dependencies/integration: part of the SCI service stack; active only under `CONFIG_IMX_SCU`.
- Risks/study notes: disabled-config behavior is asymmetric: `is_resource_owned()` returns `true`, not an error, which avoids blocking consumers in non-SCU builds but can mask absence of the feature.
