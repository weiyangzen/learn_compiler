# Research: sources/bpf-next/security/selinux/ss/hashtab.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/hashtab.h`
Purpose: public internal API for the generic SELinux hashtable.

Important symbols/configuration: `struct hashtab_key_params` carries caller-supplied hash/compare callbacks; inline `hashtab_insert()` and `hashtab_search()` compute bucket index and preserve comparator ordering; `HASHTAB_MAX_NODES` caps element count at `U32_MAX`.

Dependencies/integration: generic enough for multiple policy structures, but tailored to kernel constraints with `cond_resched()` in insert and power-of-two table sizing assumptions.

Risks/study notes: `hashtab_insert()` returns `-EINVAL` if the table was never sized, so initialization order matters; comparator ordering must be total enough for early-break search behavior to be valid.
