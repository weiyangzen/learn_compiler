# Research: sources/bpf-next/include/sound/madera-pdata.h

Source group: `group-003851-8e81d434fb02`
Grouped report: `Docs/researches/groups/group-003851-8e81d434fb02_research.md`

## `sources/bpf-next/include/sound/madera-pdata.h`
- Platform data schema for Cirrus Madera codec configuration.
- Important symbols: array-size constants and `struct madera_codec_pdata` fields for channel clocks, DMIC refs, input modes, mono outputs, and PDM speaker formats.
- Dependencies: only basic types.
- Integration role: board/platform code can preconfigure analog/digital routing constraints for Madera-family codecs.
- Risks/study notes: array dimensions encode hardware limits; callers must map indexes to datasheet semantics correctly.
