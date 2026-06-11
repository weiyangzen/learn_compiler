# Research: sources/bpf-next/lib/zstd/compress/zstd_preSplit.h

Source group: `group-003992-410e810a110b`
Grouped report: `Docs/researches/groups/group-003992-410e810a110b_research.md`

## `sources/bpf-next/lib/zstd/compress/zstd_preSplit.h`
Purpose: public interface for the pre-split heuristic.

Important symbols/configuration:
- `ZSTD_SLIPBLOCK_WORKSPACESIZE 8208`.
- Declares `ZSTD_splitBlock()` and documents constraints on `level`, workspace alignment/size, and the current “128 KB only” limitation.

Dependencies/integration:
- Minimal header; only depends on `size_t` from `<linux/types.h>`.

Risks:
- The macro name is `SLIPBLOCK`, while the API is `splitBlock`; likely historical naming drift but easy to misread.
- Callers must respect the workspace contract and fixed block-size assumption.

Study notes:
- Read this header with `zstd_preSplit.c`; most practical behavior is encoded in assertions rather than type signatures alone.
