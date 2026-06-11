# Research: sources/bpf-next/include/linux/falloc.h

Source group: `group-003756-4d8288c50e83`
Grouped report: `Docs/researches/groups/group-003756-4d8288c50e83_research.md`

## `sources/bpf-next/include/linux/falloc.h`
- Purpose: internal fallocate/space-reservation definitions layered on top of UAPI constants.
- Important symbols: `struct space_resv` mirrors legacy XFS-style reservation ioctls; `FS_IOC_RESVSP*`, `FS_IOC_UNRESVSP*`, `FS_IOC_ZERO_RANGE`; `FALLOC_FL_MODE_MASK` constrains mutually exclusive operation bits.
- Dependencies/integration: includes `<uapi/linux/falloc.h>` for exported fallocate flags; 32-bit compat support on `CONFIG_X86_64` adds `struct space_resv_32` with packed 64-bit fields to preserve ia32 layout.
- Risks/study notes: ioctl layout is ABI-sensitive; the packed compat struct is the key detail to study for cross-arch syscall/ioctl handling. `FALLOC_FL_MODE_MASK` only covers mode bits, not extra flags like `KEEP_SIZE`.
