# Research: sources/bpf-next/lib/zstd/decompress/zstd_ddict.h

Source group: `group-003993-91f0067642fd`
Grouped report: `Docs/researches/groups/group-003993-91f0067642fd_research.md`

## `sources/bpf-next/lib/zstd/decompress/zstd_ddict.h`
Purpose: internal header for decompression-dictionary support, exposing helpers beyond the public `linux/zstd.h` API.

Important symbols/configuration:
- Declares `ZSTD_DDict_dictContent()`, `ZSTD_DDict_dictSize()`, and `ZSTD_copyDDictParameters()`.
- Includes `linux/zstd.h` for public `ZSTD_DDict` declarations and public-facing prototypes.
- Uses `../common/zstd_deps.h` for basic types.

Dependencies:
- Depends on the public zstd header for opaque types and on internal decompression context definitions being visible where `ZSTD_copyDDictParameters()` is used.

Integration role:
- Minimal bridge between the internal decompressor and the DDict implementation in `zstd_ddict.c`.
- Keeps most DDict internals private while still letting decompression code read dictionary bytes/size and copy prepared parameters.

Risks:
- Header is intentionally thin; callers still need the right internal context types in scope.
- Comment notes that many related functions are declared elsewhere, so navigation requires checking both this header and `linux/zstd.h`.

Study notes:
- Treat this as an internal supplement, not the main API surface.
- The only behaviorally important declaration here is `ZSTD_copyDDictParameters()`.
