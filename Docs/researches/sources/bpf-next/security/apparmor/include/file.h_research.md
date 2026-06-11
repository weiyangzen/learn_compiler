# Research: sources/bpf-next/security/apparmor/include/file.h

Source group: `group-004192-4b5023ca03d6`
Grouped report: `Docs/researches/groups/group-004192-4b5023ca03d6_research.md`

## `sources/bpf-next/security/apparmor/include/file.h`
Purpose: public file-mediation API, permission constants for exec transitions, and file context definition.

Important symbols/configuration: `struct aa_file_ctx` caches file label plus granted mask; `AA_X_*` bits encode transition-table indices/types/fallback flags; `aa_map_file_to_perms()` maps `struct file` open state to AppArmor perms.

Dependencies/integration: used by path/file mediators, domain transition code, and policy parsing.

Risks: `xindex` encoding is compact and overloaded; consumers must interpret table index, type, and flags consistently.

Study notes: this header is the bridge between generic file permissions and the special exec-transition encoding.
