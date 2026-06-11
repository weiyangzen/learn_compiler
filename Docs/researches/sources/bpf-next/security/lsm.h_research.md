# Research: sources/bpf-next/security/lsm.h

Source group: `group-004198-f41009c5677a`
Grouped report: `Docs/researches/groups/group-004198-f41009c5677a_research.md`

## `sources/bpf-next/security/lsm.h`
Purpose: internal LSM framework declarations and debug helpers. Important symbols: `lsm_debug`, `lsm_pr*` macros, global LSM ordering/count state, blob size globals/caches, blob allocators, and `securityfs_init()` declaration/stub. Dependencies: core LSM framework headers. Integration role: shared infrastructure header for `lsm_init.c` and related framework code. Risks/study notes: mostly framework plumbing; blob caches defined here are populated later in `lsm_init.c`.
