# Research: sources/bpf-next/include/linux/decompress/bunzip2.h

Source group: `group-003752-be80242591e1`
Grouped report: `Docs/researches/groups/group-003752-be80242591e1_research.md`

## `sources/bpf-next/include/linux/decompress/bunzip2.h`
- Purpose: declaration for the bzip2 decompressor entry point used by kernel decompression code.
- Important symbols/config: `int bunzip2(...)` with inbuf/fill/flush/output/position/error callback signature.
- Dependencies/integration: matches the generic decompressor callback shape used across preboot/initramfs decompression.
- Risks/study notes: interface is stream-capable via `fill`/`flush` callbacks; callers must honor ownership and buffer-size conventions from the generic decompression framework rather than assuming a pure in-memory transform.
