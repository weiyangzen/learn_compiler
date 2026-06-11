# Research: sources/bpf-next/include/linux/decompress/unzstd.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/unzstd.h`
- Purpose: declaration for Zstandard decompressor wrapper.
- Important symbols/config: `int unzstd(...)`.
- Dependencies/integration: generic decompression interface participant.
- Risks/study notes: function name is the only exposed API; all zstd-specific workspace assumptions live elsewhere.
