# Research: sources/bpf-next/fs/nilfs2/btnode.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/btnode.h`
- Purpose/integration: declares the B-tree node cache API used by the bmap/B-tree layer and GC helpers.
- Key symbols/deps: `struct nilfs_btnode_chkey_ctxt` carries old/new keys plus old/new `buffer_head` pointers for node relocation. Prototypes cover cache init/clear, block creation/submission/deletion, and change-key lifecycle.
- Risks/study notes: the header exposes the relocation protocol explicitly; callers must honor prepare/commit/abort sequencing or cached node state can become inconsistent.
