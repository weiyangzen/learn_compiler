# Research: sources/bpf-next/lib/zstd/compress/zstd_opt.h

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_opt.h`
Purpose: header for optimal-parser block compressors and the shared tree-update helper.

Important symbols/configuration:
- Declares `ZSTD_updateTree()` when any BT-based compressor is enabled.
- Declares `btopt`, `btultra`, `btultra2`, and their dict/extDict variants.
- Macro aliases map disabled build options to `NULL`.

Dependencies/integration:
- Depends on `zstd_compress_internal.h` types and the same compile-time exclusion matrix used in the implementation.

Risks:
- Callers must tolerate `NULL` compressor pointers when features are excluded.
- Header comments note the absence of btultra2 dict/extDict variants; caller selection logic must respect that.

Study notes:
- Best viewed as the optimal-parser dispatch surface rather than a logic-bearing file.
