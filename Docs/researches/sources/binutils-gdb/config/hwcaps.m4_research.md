# Research: sources/binutils-gdb/config/hwcaps.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/hwcaps.m4`
Purpose: detect Solaris assembler/linker support for suppressing hardware capabilities metadata.

Important symbols/configuration: `GCC_CHECK_ASSEMBLER_HWCAP`, `GCC_CHECK_LINKER_HWCAP`; export `HWCAP_CFLAGS`, `HWCAP_LDFLAGS`, and `AM_CONDITIONAL(HAVE_HWCAP, ...)`. Dependencies: Solaris targets, compiler `-Wa,-nH`, linker `-mclear-hwcap`, `AC_PROG_LD`. Integration role: lets builds strip hwcap markings when supported. Risks/study notes: assembler test is Solaris-restricted for safety; linker macro likely has a typo `LDFLAGS="$LFLAGS -mclear-hwcap"` and may ignore existing `LDFLAGS`.
