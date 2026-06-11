# Research: sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.h

Source group: `group-004367-803f16894ffb`
Grouped report: `Docs/researches/groups/group-004367-803f16894ffb_research.md`

## `sources/bpf-next/sound/soc/mediatek/mt8186/mt8186-mt6366-common.h`
- Purpose: declarations for the shared MT6366 helper routines.
- Important symbols: prototypes for `mt8186_mt6366_init()` and `mt8186_mt6366_card_set_be_link()`.
- Dependencies/integration: included by `mt8186-mt6366.c` and any other MT8186 MT6366-family machine driver that wants the shared helpers.
- Risks: the API surface is minimal, but `char *link_name` is conceptually read-only even though the type is mutable.
