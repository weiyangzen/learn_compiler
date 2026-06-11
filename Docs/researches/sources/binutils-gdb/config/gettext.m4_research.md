# Research: sources/binutils-gdb/config/gettext.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/gettext.m4`
Purpose: full GNU gettext macro suite for deciding between libc gettext, external libintl, included intl, or no NLS.

Important symbols/configuration: `AM_GNU_GETTEXT`, `AM_GNU_GETTEXT_NEED`, related cache vars and outputs `LIBINTL`, `LTLIBINTL`, `POSUB`, `USE_NLS`, `BUILD_INCLUDED_LIBINTL`, `CATOBJEXT`, defines `ENABLE_NLS`, `HAVE_GETTEXT`, `HAVE_DCGETTEXT` as appropriate. Dependencies: `AM_PO_SUBDIRS`, iconv and rpath helper macros, `libintl.h`, linker tests, optional bundled `intl`. Integration role: foundational NLS configuration layer shared across GNU components. Risks/study notes: complex and stateful; behavior differs when included intl is permitted versus external-only; much of the logic exists to distinguish GNU gettext from insufficient libc/X/Open variants.
