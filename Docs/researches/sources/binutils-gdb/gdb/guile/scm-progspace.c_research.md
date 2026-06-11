# Research: sources/binutils-gdb/gdb/guile/scm-progspace.c

Source group: `group-000315-dfe5c5076686`
Grouped report: `Docs/researches/groups/group-000315-dfe5c5076686_research.md`

## `sources/binutils-gdb/gdb/guile/scm-progspace.c`
- Purpose: wraps GDB `program_space` objects as `<gdb:progspace>` smobs and exposes progspace queries plus progspace-local pretty-printer lists.
- Important symbols: `pspace_smob` stores raw `program_space*`, `pretty_printers`, and `containing_scm`; `psscm_pspace_data_key` caches one smob per progspace; `psscm_deleter` invalidates the smob and unprotects it when the progspace is deleted.
- Dependencies/integration: depends on GDB’s `program_spaces` registry, objfile iteration, and pretty-printer layering; `current-progspace` and `progspaces` provide Scheme-visible entry points that pretty-printer lookup uses indirectly.
- Risks: validity is explicit, not implicit; callers must use `progspace-valid?` or validated access paths after deletion. Pretty-printer list access does not require validity, so stale progspace objects can still carry Scheme-side printer lists even after the core progspace pointer is cleared.
- Study notes: `progspace-objfiles` excludes separate debug objfiles by checking `separate_debug_objfile_backlink == NULL`; object identity is stable through the registry cache and GC protection.
