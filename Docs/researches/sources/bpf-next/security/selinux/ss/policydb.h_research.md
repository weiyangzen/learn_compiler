# Research: sources/bpf-next/security/selinux/ss/policydb.h

Source group: `group-004202-20c0a02947de`
Grouped report: `Docs/researches/groups/group-004202-20c0a02947de_research.md`

## `sources/bpf-next/security/selinux/ss/policydb.h`
Purpose: type and API definition for the SELinux policy database and on-disk buffer helpers.

Important symbols/configuration: datum structs (`perm_datum`, `class_datum`, `role_datum`, `type_datum`, `user_datum`, etc.), `struct policydb`, `struct ocontext`, `struct genfs`, symbol indices `SYM_*`, object-context indices `OCON_*`, config flags `POLICYDB_CONFIG_MLS`, `REJECT_UNKNOWN`, `ALLOW_UNKNOWN`, and constants like `OBJECT_R`/`OBJECT_R_VAL`. Inline `next_entry()` and `put_entry()` are the low-level binary readers/writers.

Dependencies: includes `symtab`, `avtab`, `sidtab`, `ebitmap`, MLS/context/constraint types. Exposes search helpers used by `services.c`.

Integration role: shared contract between policy load/store code and policy consumers. `services.c` and `sidtab.c` rely on this layout directly for access checks, context conversion, and policy reload.

Risks: many fields are subtly 1-based (`value`, role/type/class IDs) while arrays are 0-based. `struct policy_file` is just a moving pointer plus remaining length, so callers must preserve original base/size themselves if needed. `__randomize_layout` means external code must not rely on field offsets.

Study notes: `policydb` combines symbolic tables, fast index arrays, transition tables, object contexts, and feature bitmaps. The header is the quickest way to understand what `policydb.c` is building.
