# Research: sources/binutils-gdb/gdb/guile/scm-arch.c

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/guile/scm-arch.c`
- Purpose: exposes GDB architecture objects and builtin architecture-dependent types to Guile as `<gdb:arch>` smobs.
- Important symbols: `struct arch_smob`; cache `arch_object_data` keyed by `gdbarch`; converters `arscm_scm_from_arch`, `arscm_get_gdbarch`; predicates/accessors `gdbscm_arch_p`, `gdbscm_current_arch`, `gdbscm_arch_name`, charset queries, and a family of builtin type accessors like `gdbscm_arch_int_type`, `gdbscm_arch_uint64_type`.
- Dependencies: `gdbarch`, `builtin_type`, charset helpers, and Guile smob registration utilities from `guile-internal.h`.
- Integration role: gives Scheme scripts stable access to architecture identity and canonical primitive types, reusing one protected SCM object per `gdbarch`.
- Risks: cached SCM objects are permanently protected and live for the session, which is intentional but means this layer assumes `gdbarch` lifetime spans the process.
- Study notes: the design mirrors other Guile object wrappers: make a smob, cache it in a GDB registry keyed by the underlying object, and expose simple Scheme procedures around core accessors.
