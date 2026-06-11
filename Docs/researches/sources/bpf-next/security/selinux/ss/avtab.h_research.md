# Research: sources/bpf-next/security/selinux/ss/avtab.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/avtab.h`
Purpose: type definitions and API for SELinux access vector tables.

Important symbols/configuration: `struct avtab_key` encodes source type, target type, class, and a `specified` mask covering allow/audit/type/xperm variants plus `AVTAB_ENABLED`; `struct avtab_extended_perms` stores 256-bit permission blocks keyed by subtype/driver; `struct avtab`, `avtab_node`, and helper prototypes define allocation, search, read/write, and non-unique insertion.

Dependencies/integration: imports `security.h` for shared permission bitmap types and is used by policy parsing, runtime access computation, and conditional-policy handling.

Risks/study notes: `AVTAB_ENABLED_OLD` versus `AVTAB_ENABLED` reflects on-disk compatibility baggage; callers must respect that type rules and xperm rules have different uniqueness semantics.
