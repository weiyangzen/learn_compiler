# Research: sources/bpf-next/security/selinux/ss/context.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/context.h`
Purpose: defines SELinux internal security-context representation and inline helpers for copying, destroying, comparing, and manipulating MLS portions.

Important symbols/configuration: `struct context` holds `user`, `role`, `type`, optional unmappable string form `str/len`, and `mls_range`; helpers include `context_cpy()`, `context_equal()`, `context_destroy()`, and MLS-specific copy variants (`mls_context_cpy_low/high/glblub`).

Dependencies/integration: depends on `ebitmap.h`, `mls_types.h`, and `security.h`; used throughout SID translation, policy services, MLS computation, and context hashing.

Risks/study notes: a context with `len != 0` is treated as invalid/string-only and bypasses structured equality; copy helpers mix `GFP_ATOMIC` string allocation with ebitmap duplication, so partial-failure cleanup paths are important.
