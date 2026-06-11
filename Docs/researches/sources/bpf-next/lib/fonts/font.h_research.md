# Research: sources/bpf-next/lib/fonts/font.h

Source group: `group-003969-4b80db46995d`
Grouped report: `Docs/researches/groups/group-003969-4b80db46995d_research.md`

## `sources/bpf-next/lib/fonts/font.h`
- Purpose: local shared definitions for built-in font assets.
- Important symbols/config: `FONT_EXTRA_WORDS`, packed `struct font_data { unsigned int extra[4]; unsigned char data[]; }`, and integer indices like `FONT10x18_IDX`, `VGA8x16_IDX`, `TER16x32_IDX`.
- Dependencies/integration: includes `<linux/font.h>` and provides the metadata layout used by generated/static font blobs such as `font_10x18.c`.
- Risks/study notes: the numeric indices behave like an internal ABI for consumers of `struct font_desc`, and the packed flexible-array layout must stay consistent with readers that interpret `extra[]`.
