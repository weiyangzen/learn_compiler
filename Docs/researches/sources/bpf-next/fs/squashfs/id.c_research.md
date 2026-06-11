# Research: sources/bpf-next/fs/squashfs/id.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/id.c`
- Purpose: UID/GID lookup-table handling.
- Important symbols: `squashfs_get_id()` converts inode-stored uid/gid indexes into 32-bit IDs; `squashfs_read_id_index_table()` validates the lookup-table index area.
- Dependencies: metadata reads and `id_table` in `squashfs_sb_info`.
- Integration role: `inode.c` calls it during inode materialization.
- Risks: malformed tables can corrupt ownership reporting, so mount-time range/order checks are important.
- Study notes: IDs are stored indirectly for space efficiency; on-disk inode fields hold indexes, not raw IDs.
