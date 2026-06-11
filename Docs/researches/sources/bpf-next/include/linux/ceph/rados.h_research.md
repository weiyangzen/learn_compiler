# Research: sources/bpf-next/include/linux/ceph/rados.h

Source group: `group-003748-f9c6bba53dea`
Grouped report: `Docs/researches/groups/group-003748-f9c6bba53dea_research.md`

## `sources/bpf-next/include/linux/ceph/rados.h`
Purpose: core RADOS shared types/constants: FSID, snap IDs, timespec, PG/object layout, eversion, OSD state/map flags, OSD op opcode definitions, op flags, xattr/watch/copy-from enums, and wire `ceph_osd_op`. It depends only on `msgr.h`, integrates as the storage-layer ABI beneath both OSD map and client request code, and carries significant compatibility risk because helper predicates encode semantic exceptions (notably `CALL` read-bit special case) on top of raw opcode bitfields.
