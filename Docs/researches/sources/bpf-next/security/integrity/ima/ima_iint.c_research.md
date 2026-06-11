# Research: sources/bpf-next/security/integrity/ima/ima_iint.c

Source group: `group-004195-fc0b389122d2`
Grouped report: `Docs/researches/groups/group-004195-fc0b389122d2_research.md`

## `sources/bpf-next/security/integrity/ima/ima_iint.c`
- Manages allocation, lookup, initialization, and freeing of `ima_iint_cache`, the per-inode integrity cache stored in the LSM inode blob.
- `ima_iint_find()` returns the cache only for `IS_IMA(inode)` inodes. `ima_inode_get()` lazily allocates from `ima_iint_cache`, initializes status/hash/flags, sets `S_IMA`, and stores the pointer in `inode->i_security`.
- `ima_iint_lockdep_annotate()` assigns mutex lock classes by stack depth to avoid false positives on layered filesystems such as overlayfs.
- Integration role: nearly every measurement/appraisal path depends on this cache to avoid recomputation and to track per-hook appraisal state, change notifications, and PCR coverage.
- Study note: freeing happens via the LSM `inode_free_security_rcu` hook, not synchronously with inode teardown.
