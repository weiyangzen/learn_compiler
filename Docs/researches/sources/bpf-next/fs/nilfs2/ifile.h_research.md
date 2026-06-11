# Research: sources/bpf-next/fs/nilfs2/ifile.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/ifile.h`
- Purpose/integration: small helper/prototype header for mapping raw inode records inside ifile blocks and for public ifile operations.
- Key symbols/deps: inline `nilfs_ifile_map_inode()/unmap_inode()` wrap `nilfs_palloc_entry_offset()` plus `kmap_local_folio()`. Declares create/delete/get/count/read operations.
- Risks/study notes: the inline mapper exposes that raw inode access is block-entry based, not via separate typed buffers.
