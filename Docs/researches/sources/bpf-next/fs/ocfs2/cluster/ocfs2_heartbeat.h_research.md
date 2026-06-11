# Research: sources/bpf-next/fs/ocfs2/cluster/ocfs2_heartbeat.h

Source group: `group-003639-fbb249368102`
Grouped report: `Docs/researches/groups/group-003639-fbb249368102_research.md`

## `sources/bpf-next/fs/ocfs2/cluster/ocfs2_heartbeat.h`
Minimal on-disk ABI definition for a heartbeat slot block: sequence, node id, checksum, generation, and dead-threshold milliseconds. The sole important symbol is `struct o2hb_disk_heartbeat_block`, which is read/written directly by `heartbeat.c`. Integration role is binary layout compatibility across nodes and versions; risk is that field ordering/endianness are fixed ABI, so any change would be protocol- and disk-format-breaking. Study notes: this is the format to keep in mind while reading CRC checks and slot comparison logic.
