# Research: sources/binutils-gdb/gdb/guile/guile-internal.h

Source group: `group-000313-29b37ce39dc0`
Grouped report: `Docs/researches/groups/group-000313-29b37ce39dc0_research.md`

## `sources/binutils-gdb/gdb/guile/guile-internal.h`
- Purpose: central internal header for GDB’s Guile integration, defining internal helper types, wrapper conventions, exception-translation support, smob infrastructure, and cross-module function declarations.
- Important symbols: `scheme_variable`, `scheme_function`, `scheme_integer_constant`; `as_a_scm_t_subr` overloads to safely cast valid Guile subr signatures; boolean wrapper macros `gdbscm_is_bool/false/true`; smob base structs `gdb_smob`, `chained_gdb_smob`, `eqable_gdb_smob`; exception bridge type `gdbscm_gdb_exception`, `unpack`, `GDBSCM_HANDLE_GDB_EXCEPTION`, and template `gdbscm_wrap`.
- Dependencies: pulls in Guile C API (`libguile.h`) plus many GDB internals: symbol/block/type/value APIs, extension hooks, objfiles, top-level control. It also contains a C++20/GCC compatibility workaround that forces `SCM_DEBUG_TYPING_STRICTNESS 0`.
- Integration role: acts as the shared private ABI for all `guile/*.c` modules. Most Guile-facing files depend on these declarations for registering functions, making smobs, converting errors, and interacting with GDB objects.
- Risks: the Guile/GDB exception boundary is delicate. Comments explicitly warn that Guile-facing code must avoid destructors unless wrapped because Guile exceptions use SJLJ. Misusing `gdbscm_wrap` or throwing raw GDB exceptions across Guile can corrupt control flow.
- Study notes: this file is the conceptual map of the Guile subsystem. The smob taxonomy and `gdbscm_wrap` pattern explain most design decisions in the implementation files.
