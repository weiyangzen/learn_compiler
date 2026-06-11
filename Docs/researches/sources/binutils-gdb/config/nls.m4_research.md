# Research: sources/binutils-gdb/config/nls.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/nls.m4`
Purpose: minimal NLS enable/disable and `mkinstalldirs` helper macros.

Important symbols/configuration: `AM_NLS` sets `USE_NLS`; `AM_MKINSTALLDIRS` computes `MKINSTALLDIRS`. Dependencies: `AC_ARG_ENABLE`, `ac_aux_dir`. Integration role: lightweight support layer used by gettext/NLS consumers. Risks/study notes: mostly historical glue.
