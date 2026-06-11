# Research: sources/bpf-next/security/selinux/ss/context.c

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/context.c`
Purpose: provides hashing for internal SELinux `struct context` values.

Important symbols/configuration: `context_compute_hash()` hashes invalid/string-only contexts using `full_name_hash()` over `str/len`, while valid structured contexts hash `user`, `role`, `type`, then MLS range via `mls_range_hash()`.

Dependencies/integration: depends on `context.h`, `mls.h`, and kernel jhash/full-name hash helpers; likely used by SID/context lookup tables or caches where stable context hashing matters.

Risks/study notes: the function relies on the invariant that contexts from different policies never mix; invalid contexts are intentionally hashed differently from valid structured ones, matching `context_equal()` semantics.
