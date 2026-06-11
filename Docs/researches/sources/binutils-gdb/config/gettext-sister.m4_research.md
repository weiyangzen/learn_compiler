# Research: sources/binutils-gdb/config/gettext-sister.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/gettext-sister.m4`
Purpose: reuse gettext configuration from a sibling build tree instead of reprobling.

Important symbols/configuration: `ZW_GNU_GETTEXT_SISTER_DIR`; sources `uninstalled-config.sh` from sibling gettext build, otherwise falls back to bundled `AM_GNU_GETTEXT([external])`; sets `USE_NLS`, `LIBINTL`, `CATALOGS`, `LINGUAS`, `POSUB`, etc. Dependencies: presence of sibling gettext build products or bundled gettext macros, `po/*.po` / `po/*.gmo`. Integration role: keeps top-level/sibling projects aligned on NLS config and catalog installation. Risks/study notes: depends on sourced shell variables from generated files; catalog scanning is simple glob/sed logic.
