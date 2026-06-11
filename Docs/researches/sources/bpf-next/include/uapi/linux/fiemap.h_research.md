# Research: sources/bpf-next/include/uapi/linux/fiemap.h

Source group: `group-003870-ac153c2a5a65`
Grouped report: `Docs/researches/groups/group-003870-ac153c2a5a65_research.md`

## `sources/bpf-next/include/uapi/linux/fiemap.h`
- Purpose: generic file extent mapping ioctl ABI (`FS_IOC_FIEMAP`).
- Important symbols: `struct fiemap_extent`, `struct fiemap`, request flags `FIEMAP_FLAG_*`, compatibility mask `FIEMAP_FLAGS_COMPAT`, and extent flags `FIEMAP_EXTENT_*`.
- Dependencies/integration/risk: flexible-array output ABI over `<linux/types.h>`; consumers must size buffers and interpret partial/extensible results correctly. Extent flags encode storage semantics like delayed allocation, inline data, unwritten, and shared extents.
