# Research: sources/bpf-next/arch/arm/boot/compressed/piggy.S

Source group: `group-000684-b5d90ea8d2ce`
Grouped report: `Docs/researches/groups/group-000684-b5d90ea8d2ce_research.md`

## `sources/bpf-next/arch/arm/boot/compressed/piggy.S`
- Purpose: embeds the compressed kernel payload produced as `piggy_data` into the decompressor image.
- Important symbols/config: `input_data`, `input_data_end`, and `.incbin "arch/arm/boot/compressed/piggy_data"`.
- Dependencies/integration: `misc.c`/`decompress.c` use these symbols as the compressed input buffer.
- Risks/study notes: pure binary packaging glue.
