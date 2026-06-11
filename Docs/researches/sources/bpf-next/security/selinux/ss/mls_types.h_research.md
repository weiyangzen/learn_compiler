# Research: sources/bpf-next/security/selinux/ss/mls_types.h

Source group: `group-004201-f1794c1a1fed`
Grouped report: `Docs/researches/groups/group-004201-f1794c1a1fed_research.md`

## `sources/bpf-next/security/selinux/ss/mls_types.h`
Purpose: defines the fundamental MLS level/range structures and basic dominance/comparison macros.

Important symbols/configuration: `struct mls_level` is a sensitivity plus category bitmap; `struct mls_range` holds low/high levels; helpers/macros implement equality, dominance, incomparability, “between,” and range containment.

Dependencies/integration: depends on `security.h` and `ebitmap.h`; used by `context`, `mls`, and likely constraint evaluation code.

Risks/study notes: the macros encode the subsystem’s dominance direction conventions, so consumers must read them carefully; because they are macros/inlines over ebits, misuse can be subtle rather than type-checked.
