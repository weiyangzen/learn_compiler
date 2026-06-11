# Research: sources/bpf-next/include/linux/decompress/unlz4.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/unlz4.h`
- Purpose: declaration for LZ4 decompressor wrapper.
- Important symbols/config: `int unlz4(...)`.
- Dependencies/integration: conforms to the generic callback-based decompressor contract.
- Risks/study notes: no local buffer constants or semantics here; all operational details are external.
