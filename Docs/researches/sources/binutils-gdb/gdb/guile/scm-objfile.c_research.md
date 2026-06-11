# Research: sources/binutils-gdb/gdb/guile/scm-objfile.c

Source group: `group-000314-97efac4c7947`
Grouped report: `Docs/researches/groups/group-000314-97efac4c7947_research.md`

## `sources/binutils-gdb/gdb/guile/scm-objfile.c`
- Purpose: wraps objfiles as `<gdb:objfile>` smobs, caches one wrapper per objfile, and exposes per-objfile pretty-printer lists plus the transient “current objfile” during script loading.
- Important symbols: `objfile_smob`, registry key `ofscm_objfile_data_key`, accessors for filename/progspace/pretty-printers, and script hooks `gdbscm_source_objfile_script` / `gdbscm_execute_objfile_script`.
- Dependencies/integration: integrates with objfile registries, program spaces, and extension-language objfile script loading; pretty-printer storage is purely Scheme-side state hung off the smob.
- Risks/study notes: validity is registry-driven and deletion clears `objfile` plus unprotects the SCM; `ofscm_current_objfile` is ambient global state only valid during script source/eval calls, so callers must not retain assumptions outside those windows.
