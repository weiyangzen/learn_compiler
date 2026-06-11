# Research: sources/bpf-next/kernel/uid16.c

Source group: `group-003953-088e9169ace1`
Grouped report: `Docs/researches/groups/group-003953-088e9169ace1_research.md`

## `sources/bpf-next/kernel/uid16.c`
- Purpose: 16-bit UID/GID compatibility syscalls that translate legacy ABI values to/from modern kernel credential and group representations.
- Important symbols: wrappers like `SYSCALL_DEFINE3(chown16, ...)`, `set*16`, `get*16`, `getgroups16`, `setgroups16`; helper conversions `groups16_to_user()` / `groups16_from_user()`.
- Dependencies/config: depends on high/low UID/GID conversion helpers, credentials/current user namespace, standard `__sys_*` credential mutators, and group management helpers.
- Integration role: preserves old userspace ABI while delegating all real semantics to modern kernel credential paths.
- Risks: conversion is namespace-aware and munged; invalid mappings return compatibility overflow values, so callers must not assume round-tripping; group import validates each mapped `kgid`.
- Study notes: almost every syscall is a thin adapter. The only materially interesting logic is in group list translation and the namespace-sensitive `getres*16` paths.
