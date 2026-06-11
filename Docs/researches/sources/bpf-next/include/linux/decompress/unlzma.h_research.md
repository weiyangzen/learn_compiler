# Research: sources/bpf-next/include/linux/decompress/unlzma.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/unlzma.h`
- Purpose: declaration for LZMA decompressor wrapper.
- Important symbols/config: `int unlzma(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: parameter naming uses `posp`, consistent with generic API; otherwise just a thin declaration.
