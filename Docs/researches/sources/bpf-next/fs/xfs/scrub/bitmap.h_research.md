# Research: sources/bpf-next/fs/xfs/scrub/bitmap.h

Source group: `group-003693-60bb3fdb445b`
Grouped report: `Docs/researches/groups/group-003693-60bb3fdb445b_research.md`

## `sources/bpf-next/fs/xfs/scrub/bitmap.h`

Purpose: Public API for sparse 32-bit and 64-bit interval bitmaps used throughout scrub/repair.

Important symbols/configuration:
- Defines `struct xbitmap64` and `struct xbitmap32`.
- Exposes full mutation/query API and callback typedefs `xbitmap64_walk_fn` / `xbitmap32_walk_fn`.
- Documents iterator return semantics, especially the special `-ECANCELED` convention.

Dependencies/integration:
- Consumed by typed wrappers and repair modules that need extent sets over AG blocks, fsblocks, or aginos.

Risks:
- API assumes callers understand interval semantics and non-modification during walks.
- Length type is unsigned; zero-length calls are not described as valid.

Study notes:
- Read this header first to understand the repair modules’ bitmap abstractions before diving into `bitmap.c`.
