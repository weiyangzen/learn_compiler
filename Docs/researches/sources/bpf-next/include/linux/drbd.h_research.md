# Research: sources/bpf-next/include/linux/drbd.h

Source group: `group-003754-0cf58de50e75`
Grouped report: `Docs/researches/groups/group-003754-0cf58de50e75_research.md`

## `sources/bpf-next/include/linux/drbd.h`
Primary DRBD shared ABI header defining replication policies, error/return codes, protocol versions, connection/disk/role states, packed state bitfields, metadata flags, UUID indices, and magic numbers. Important symbols are the many enums (`drbd_conns`, `drbd_disk_state`, `drbd_ret_code`, etc.), `union drbd_state`, and constants such as `DRBD_MAGIC_*`, `MAX_PEERS`, and metadata index values. Dependencies are minimal but the header is dual-use in kernel and userspace, with custom endianness handling when not in-kernel; integration role is the canonical protocol/config/state vocabulary across DRBD kernel and userspace tooling. Risks/study notes: enum ordering is documented as stable/append-only in several places, `union drbd_state` bitfield layout is explicitly endianness/ABI sensitive, and many constants are wire/on-disk ABI rather than internal-only values.
