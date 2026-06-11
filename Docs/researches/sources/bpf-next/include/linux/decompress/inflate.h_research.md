# Research: sources/bpf-next/include/linux/decompress/inflate.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/inflate.h`
- Purpose: declaration for gzip/inflate decompressor wrapper.
- Important symbols/config: `int gunzip(...)`.
- Dependencies/integration: same generic decompression callback contract as other algorithms; commonly paired with `decompress_method()`.
- Risks/study notes: name is `gunzip` rather than `inflate`, so generic dispatch code typically maps algorithm detection to this wrapper.
