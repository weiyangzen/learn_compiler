# Research: sources/bpf-next/lib/zstd/common/bitstream.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/bitstream.h`
- Header-only forward encoder / reverse decoder bitstream implementation used by zstd’s entropy coders.
- Key symbols are `BIT_CStream_t`, `BIT_DStream_t`, `BIT_initCStream()`, `BIT_addBits*()`, `BIT_flushBits*()`, `BIT_closeCStream()`, `BIT_initDStream()`, `BIT_readBits*()`, and `BIT_reloadDStream*()`; it depends on `mem.h`, `compiler.h`, `debug.h`, `error_private.h`, and `bits.h`.
- Risks/study points: reverse-direction semantics are easy to misread, many functions are intentionally “unsafe” under documented preconditions, and end-of-stream correctness depends on the explicit end mark and `bitsConsumed` accounting.
