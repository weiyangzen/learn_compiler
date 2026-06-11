# Research: sources/bpf-next/fs/xfs/xfs_platform.h

Source group: `group-003705-b242d62215aa`
Grouped report: `Docs/researches/groups/group-003705-b242d62215aa_research.md`

## `sources/bpf-next/fs/xfs/xfs_platform.h`
Purpose: platform/kernel adaptation layer and broad umbrella include for XFS.

Important symbols/configuration:
- Pulls in kernel headers, core XFS headers, and defines XFS scalar typedefs (`xfs_off_t`, `xfs_ino_t`, `xfs_daddr_t`, etc.).
- Configuration-derived debug/warn macros (`DEBUG`, `DEBUG_EXPENSIVE`, `XFS_ASSERT_FATAL`, `XFS_WARN`).
- Assertion/corruption helpers: `ASSERT`, `ASSERT_ALWAYS`, `XFS_IS_CORRUPT`.
- Common utility macros/functions: `howmany`, rounding helpers, `log2_if_power2`, `mask64_if_power2`, `kmem_to_page`.
- Device and runtime shims: `xfs_rw_bdev`, `current_cpu`, sysctl aliases, endian/native-host handling.
- Defines `STATIC` as `static noinline`, which shapes many functions in this subset.

Dependencies/integration:
- Nearly every XFS source file includes this first; it centralizes common environment assumptions.
- Bridges Linux kernel APIs with XFS-local conventions.

Risks:
- This header has high blast radius: changing macros or included headers can affect the whole filesystem.
- `XFS_IS_CORRUPT` has side effects beyond boolean evaluation because it reports corruption.

Study notes:
- Treat it as policy plus portability glue, not a passive include file.
- Many debugging and corruption-reporting behaviors originate here.
