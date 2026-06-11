# Research: sources/bpf-next/fs/9p/cache.c

Source group: `group-003522-0047ed65553f`
Grouped report: `Docs/researches/groups/group-003522-0047ed65553f_research.md`

## `sources/bpf-next/fs/9p/cache.c`
- Purpose: FS-Cache integration for 9P sessions and regular-file inodes.
- Dependencies/integration: acquires a volume cookie keyed by `dev_name` plus `cachetag`/`aname`, normalizes `/` to `;`, and acquires per-inode cookies keyed by qid path/version. Risks/study notes: cache namespace uniqueness matters; `-EBUSY` on volume acquisition is treated specially and disables caching for that session rather than failing the mount outright.
