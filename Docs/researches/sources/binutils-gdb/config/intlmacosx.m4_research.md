# Research: sources/binutils-gdb/config/intlmacosx.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/intlmacosx.m4`
Purpose: detect Mac OS X CoreFoundation/CoreServices APIs needed by gettext locale handling.

Important symbols/configuration: `gt_INTL_MACOSX`; defines `HAVE_CFPREFERENCESCOPYAPPVALUE`, `HAVE_CFLOCALECOPYPREFERREDLANGUAGES`, exports `INTL_MACOSX_LIBS`. Dependencies: linking against frameworks via `-Wl,-framework`. Integration role: augments gettext/libintl link flags on macOS when those APIs are used. Risks/study notes: explicitly avoids `CFLocaleCopyCurrent` due to changed semantics on newer macOS; macOS 14+ requires explicit CoreServices linkage.
