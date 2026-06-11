# Research: sources/bpf-next/fs/squashfs/fragment.c

Source group: `group-003673-5cad9c738ca1`
Grouped report: `Docs/researches/groups/group-003673-5cad9c738ca1_research.md`

## `sources/bpf-next/fs/squashfs/fragment.c`
- Purpose: fragment-table lookup for tail-packed file ends.
- Important symbols: `squashfs_frag_lookup()` resolves fragment index to on-disk block and size; `squashfs_read_fragment_index_table()` reads and validates the in-memory fragment index table.
- Dependencies: fragment index arrays in `squashfs_sb_info`, metadata cache/table reads.
- Integration role: regular-file inode parsing and fragment-backed reads use this layer.
- Risks: relatively light sanity checking compared with inode/id lookup tables; correctness depends on caller-supplied `fragment` being within `msblk->fragments`.
- Study notes: fragment tables exist because multiple file tails may be packed into shared compressed blocks.
