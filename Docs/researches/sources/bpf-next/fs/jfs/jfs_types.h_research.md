# Research: sources/bpf-next/fs/jfs/jfs_types.h

Source group: `group-003601-cc06c8268c6f`
Grouped report: `Docs/researches/groups/group-003601-cc06c8268c6f_research.md`

## `sources/bpf-next/fs/jfs/jfs_types.h`
- Purpose: common low-level JFS type definitions and extent helpers used across filesystem, journal, and xattr code.
- Important symbols/configuration: `tid_t`/`lid_t` are `u16`; `struct timestruc_t` is JFS-specific; `pxd_t` packs a 24-bit length plus 40-bit address across `len_addr`/`addr2`; `dxd_t` wraps a data extent with flags like `DXD_INLINE` and `DXD_EXTENT`.
- Dependencies/integration: `pxd_t` helpers (`PXDlength`, `PXDaddress`, `lengthPXD`, `addressPXD`) are used throughout log records, superblocks, mount geometry, and transaction map updates; `component_name` feeds Unicode conversion helpers.
- Risks/study notes: these are binary layout primitives, so masking/shifting/endian conversion is critical; any bug in `pxd_t` packing would corrupt all callers, making this header foundational for on-disk correctness.
