# Research: sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.h

Source group: `group-003691-9f96934ee285`
Grouped report: `Docs/researches/groups/group-003691-9f96934ee285_research.md`

## `sources/bpf-next/fs/xfs/libxfs/xfs_rtbitmap.h`
- Purpose: defines realtime bitmap/summary helper types, geometry conversion helpers, raw word/info accessors, block-op selector, query callback types, and the RT public API surface.
- Important symbols: `struct xfs_rtalloc_args`, conversion helpers like `xfs_rtb_to_rtx`, `xfs_rgbno_to_rtx`, `xfs_rtx_to_rbmblock`, `xfs_rtx_to_rbmword`, raw accessors `xfs_rtbitmap_{get,set}word`, `xfs_suminfo_{get,add}`, `xfs_rtblock_ops`, `struct xfs_rtalloc_rec`.
- Key configuration/invariants: nearly every helper branches on `xfs_has_rtgroups(mp)` and sometimes `m_rtxblklog >= 0`, so geometry differs between legacy realtime and rtgroup mode; bitmap words and summary words use legacy native-endian vs rtgroup big-endian encodings.
- Dependencies: `xfs_rtgroup.h`, mount geometry fields, buffer op tables from the `.c` file, and `CONFIG_XFS_RT` feature gating.
- Integration role: acts as the arithmetic and access layer that lets higher-level RT allocator code stay mostly word/block agnostic.
- Risks: these helpers hide several format switches, so mixing legacy and rtgroup assumptions will silently break offsets or endianness; some “roundup” helpers still assume extent-size semantics even when the shift fast path is enabled.
- Study notes: keep this header open while reading `xfs_rtbitmap.c`; most of the scan/update code is only readable once the `rtx`/`rtb`/`rbmblock` conversion helpers are clear.
