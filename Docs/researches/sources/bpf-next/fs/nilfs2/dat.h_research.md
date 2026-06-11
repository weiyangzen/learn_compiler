# Research: sources/bpf-next/fs/nilfs2/dat.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/dat.h`
- Purpose/integration: declares the DAT lifecycle, translation, update, and query API consumed by B-tree/direct/GC/ioctl code.
- Key symbols/deps: prepare/commit/abort triplets for alloc/start/end/update; operational helpers `translate`, `mark_dirty`, `freev`, `move`, `get_vinfo`, and `read`.
- Risks/study notes: the split prepare/commit API signals that callers are expected to compose DAT changes into larger metadata transactions rather than making one-shot edits.
