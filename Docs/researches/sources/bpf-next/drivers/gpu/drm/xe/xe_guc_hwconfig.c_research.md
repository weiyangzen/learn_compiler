# Research: sources/bpf-next/drivers/gpu/drm/xe/xe_guc_hwconfig.c

Source group: `group-001837-ad4142c82cdf`
Grouped report: `Docs/researches/groups/group-001837-ad4142c82cdf_research.md`

## `sources/bpf-next/drivers/gpu/drm/xe/xe_guc_hwconfig.c`
Purpose: fetches the GuC HWCONFIG blob, stores it in a pinned BO, copies it to host buffers, and provides dump/lookup helpers. Important symbols: `send_get_hwconfig()`, `xe_guc_hwconfig_init()`, `xe_guc_hwconfig_dump()`, and `xe_guc_hwconfig_lookup_u32()`; initialization is GT0-only and gated to ADL-P or graphics version `>= 1255`. Dependencies/integration: GuC MMIO action `XE_GUC_ACTION_GET_HWCONFIG`, managed GGTT BO allocation, `xe_map_memcpy_from()`, and DRM printers. Risks/study notes: parsing is intentionally generic and defensive, but `lookup_u32()` does not validate that a matched attribute is actually one dword long before reading `hwconfig[i]`; malformed firmware data could therefore produce misleading values.
