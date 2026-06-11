# Research: sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.h

Source group: `group-001609-182bfb5ac1c4`
Grouped report: `Docs/researches/groups/group-001609-182bfb5ac1c4_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/ras/rascore/ras_mp1.h`
Purpose: MP1 interface types and public API. Important symbols: `struct ras_mp1_ip_func`, `struct ras_mp1`, `ras_mp1_get_bank_count`, `ras_mp1_dump_bank`; integration role is storing both sys-function and IP-function vtables inside core state; study note: CE and DE bank dumping intentionally share the same abstraction.
