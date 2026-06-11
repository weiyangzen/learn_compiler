# Research: sources/bpf-next/include/linux/soc/mediatek/dvfsrc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/mediatek/dvfsrc.h`
- Purpose: client API for MediaTek DVFSRC request/query interface.
- Important symbols: `enum mtk_dvfsrc_cmd`, `mtk_dvfsrc_send_request()`, and `mtk_dvfsrc_query_info()`.
- Dependencies/integration: available behind `CONFIG_MTK_DVFSRC`; otherwise stubs return `-ENODEV`, allowing unconditional call sites.
- Risks/study notes: API uses generic `u32 cmd`/`u64 data` and `int *data`, so type discipline is entirely by command convention.
