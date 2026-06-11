# Research: sources/bpf-next/drivers/block/rbd_types.h

Source group: `group-001067-01978c2285fa`
Grouped report: `Docs/researches/groups/group-001067-01978c2285fa_research.md`

## `sources/bpf-next/drivers/block/rbd_types.h`
- Purpose: shared constants and on-disk type definitions for the RBD driver, covering format-1/format-2 naming, locking, notify op codes, object-map states, and v1 header layout.
- Important symbols: `RBD_HEADER_PREFIX`, `RBD_OBJECT_MAP_PREFIX`, `RBD_ID_PREFIX`, `RBD_V1_DATA_FORMAT`, `RBD_V2_DATA_FORMAT`; lock identifiers `RBD_LOCK_NAME`, `RBD_LOCK_TAG`, `RBD_LOCK_COOKIE_PREFIX`; notify enum `rbd_notify_op`; object-map states `OBJECT_NONEXISTENT`, `OBJECT_EXISTS`, `OBJECT_PENDING`, `OBJECT_EXISTS_CLEAN`.
- ABI/on-disk relevance: `struct rbd_image_header_ondisk` and `struct rbd_image_snap_ondisk` describe the packed v1 metadata format that `rbd.c` validates and decodes directly. Header text/signature/version constants are part of that compatibility contract.
- Integration role: `rbd.c` uses these definitions for naming Ceph objects, interpreting object-map flags, decoding notifications, and parsing legacy headers. The file is small but central to metadata interoperability.
- Risks: packed structs and fixed string constants are wire/on-disk sensitive; any mismatch would break legacy image discovery. The object-map state values are also protocol-level assumptions shared with Ceph object-class methods.
- Study notes: read this before `rbd.c` if you need to understand why header/object names look different between image format 1 and 2.
