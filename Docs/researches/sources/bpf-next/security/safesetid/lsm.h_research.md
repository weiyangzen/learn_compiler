# Research: sources/bpf-next/security/safesetid/lsm.h

Source group: `group-004199-b46b64aa2374`
Grouped report: `Docs/researches/groups/group-004199-b46b64aa2374_research.md`

## `sources/bpf-next/security/safesetid/lsm.h`
- Purpose: shared types and externs for the SafeSetID LSM.
- Important symbols: `enum sid_policy_type`, `kid_t` union, `enum setid_type`, `struct setid_rule`, `struct setid_ruleset`, `SETID_HASH_BITS`, `INVALID_ID`, exported RCU policy pointers, `safesetid_init_securityfs()`.
- Dependencies/integration: depends on kernel UID/GID wrappers (`kuid_t`, `kgid_t`) and generic hash table support. `struct setid_ruleset` is the in-memory policy exchanged between `lsm.c` and `securityfs.c`.
- Risks/study notes: `kid_t` is a tagged union, so correct interpretation depends entirely on `enum setid_type`. Reviewers should track type flow carefully when reading lookup code.
