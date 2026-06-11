# Research: sources/bpf-next/include/linux/decompress/unlzo.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/unlzo.h`
- Purpose: declaration for LZO decompressor wrapper.
- Important symbols/config: `int unlzo(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: same streaming/memory caveats as the other decompressors apply.
