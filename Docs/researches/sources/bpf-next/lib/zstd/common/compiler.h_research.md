# Research: sources/bpf-next/lib/zstd/common/compiler.h

Source group: `group-003989-f459927230c7`
Grouped report: `Docs/researches/groups/group-003989-f459927230c7_research.md`

## `sources/bpf-next/lib/zstd/common/compiler.h`
- Cross-compiler portability layer for zstd: inlining policy, attributes, prefetch, vectorization hints, branch prediction, alignment, fallthrough, and sanitizer workarounds.
- Important symbols/macros include `FORCE_INLINE_TEMPLATE`, `HINT_INLINE`, `PREFETCH_*`, `LIKELY/UNLIKELY`, `ZSTD_UNREACHABLE`, `ZSTD_ALIGNOF`, `ZSTD_ALLOW_POINTER_OVERFLOW_ATTR`, and wrapped pointer helpers.
- Integration note: this file is pervasive infrastructure; the most ABI/tooling-relevant pieces are the target attributes and the sanitizer annotations for pointer-overflow-heavy decoder code.
