# Research: sources/bpf-next/tools/testing/selftests/landlock/wrappers.h

Source group: `group-004632-16a88508295e`
Grouped report: `Docs/researches/groups/group-004632-16a88508295e_research.md`

## `sources/bpf-next/tools/testing/selftests/landlock/wrappers.h`
- Purpose: syscall wrappers for Landlock APIs plus `sys_gettid()`.
- Key symbols: inline wrappers for `landlock_create_ruleset`, `landlock_add_rule`, `landlock_restrict_self`; guarded by `#ifndef` so libc/kernel headers can override when available.
- Dependencies: raw `syscall(__NR_...)`, Linux UAPI headers.
- Integration role: ABI-stable bridge for small helper programs and tests that cannot assume libc exposes Landlock wrappers yet.
- Risks/study notes: keeps selftests decoupled from userspace library lag; good reference for raw syscall signatures.
