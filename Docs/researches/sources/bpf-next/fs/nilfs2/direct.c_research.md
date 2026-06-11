# Research: sources/bpf-next/fs/nilfs2/direct.c

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/direct.c`
- Purpose/integration: direct block-pointer bmap implementation for small files/mappings before conversion to B-tree form.
- Key symbols/deps: pointer-array helpers over `struct nilfs_direct_node`, bmap ops `lookup`, `lookup_contig`, `insert`, `delete`, `seek_key`, `last_key`, `gather_data`, propagation via DAT updates, assignment, and `nilfs_direct_delete_and_convert()`. Depends on generic bmap alloc/end helpers and DAT when virtual block numbers are enabled.
- Risks/study notes: direct mode has a hard capacity (`NILFS_DIRECT_KEY_MAX`); `bop_check_insert` uses that to trigger conversion elsewhere. Virtual-mode propagation mutates DAT entries even when the logical key stays fixed, so direct mode still participates in copy-on-write semantics.
