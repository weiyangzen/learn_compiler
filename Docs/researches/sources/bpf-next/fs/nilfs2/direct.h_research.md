# Research: sources/bpf-next/fs/nilfs2/direct.h

Source group: `group-003623-3ff888401341`
Grouped report: `Docs/researches/groups/group-003623-3ff888401341_research.md`

## `sources/bpf-next/fs/nilfs2/direct.h`
- Purpose/integration: defines direct-pointer capacity and exposes initialization/conversion entry points.
- Key symbols/deps: `NILFS_DIRECT_NBLOCKS`, `NILFS_DIRECT_KEY_MIN/MAX`, `nilfs_direct_init()`, `nilfs_direct_delete_and_convert()`.
- Risks/study notes: these macros encode the direct-map on-disk payload capacity from `NILFS_BMAP_SIZE`; any format change here would affect compatibility.
