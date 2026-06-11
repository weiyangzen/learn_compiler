# Research: sources/bpf-next/security/keys/internal.h

Source group: `group-004196-c1da99934043`
Grouped report: `Docs/researches/groups/group-004196-c1da99934043_research.md`

## `sources/bpf-next/security/keys/internal.h`
- Purpose: private umbrella header for the keys subsystem.
- Important symbols: debug macros `kenter/kleave/kdebug`; `struct key_user`; subsystem-global trees/locks/quotas; many internal prototypes for key lookup/linking/search, GC, permissions, request-key auth, keyctl operations, DH, asymmetric pkey ops, and helper `key_is_dead()`.
- Dependencies/config: extensive kernel scheduling/cred/mm/watch_queue/compat infrastructure and many `CONFIG_*` feature guards.
- Integration role: binds the subsystem together across translation units with shared types and function declarations.
- Risks/study notes: this file is the best map of subsystem internals; many inline stubs collapse features to `-EOPNOTSUPP`, so build config strongly alters available behavior.
