# Research: sources/bpf-next/include/linux/uidgid_types.h

Source group: `group-003820-e9cb1968c80b`
Grouped report: `Docs/researches/groups/group-003820-e9cb1968c80b_research.md`

## `sources/bpf-next/include/linux/uidgid_types.h`
Purpose: defines the strongly typed wrappers `kuid_t` and `kgid_t` as structs containing `uid_t`/`gid_t`. Its main integration role is compile-time separation of kernel and userspace identity domains, used by `uidgid.h` helpers and any credential/user-namespace-aware code. Dependency surface is minimal (`linux/types.h`), but ABI/layout matters because the wrappers are single-field structs with `.val`. Study note: this file is intentionally tiny; the value is not behavior but the type distinction enforced across the tree.
