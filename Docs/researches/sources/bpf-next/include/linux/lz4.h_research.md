# Research: sources/bpf-next/include/linux/lz4.h

Source group: `group-003771-6649783570b4`
Grouped report: `Docs/researches/groups/group-003771-6649783570b4_research.md`

## `sources/bpf-next/include/linux/lz4.h`
- Purpose: full kernel-facing LZ4/LZ4HC compression and decompression API, including streaming state structures.
- Important symbols: memory/size constants (`LZ4_MEMORY_USAGE`, `LZ4_COMPRESSBOUND`, stream sizes), stream unions (`LZ4_stream_t`, `LZ4_streamHC_t`, `LZ4_streamDecode_t`), one-shot compress/decompress APIs, HC APIs, streaming dict/load/save/continue APIs, and inplace margin macro.
- Dependencies/integration: depends on kernel types and string helpers; implementations live elsewhere but this header fixes ABI-relevant state sizes and function signatures.
- Risks/study notes: several APIs differ in trust model (`decompress_fast` vs `decompress_safe`); stream structure sizes are part of caller allocation requirements, so any mismatch is fatal; dictionary/ring-buffer preconditions are extensive and must be followed exactly.
