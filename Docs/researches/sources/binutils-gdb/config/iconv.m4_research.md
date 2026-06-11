# Research: sources/binutils-gdb/config/iconv.m4

Source group: `group-000166-f214822fe980`
Grouped report: `Docs/researches/groups/group-000166-f214822fe980_research.md`

## `sources/binutils-gdb/config/iconv.m4`
Purpose: detect iconv presence, link flags, correctness, and signature quirks.

Important symbols/configuration: `AM_ICONV_LINKFLAGS_BODY`, `AM_ICONV_LINK`, `AM_ICONV`; outputs `LIBICONV`, `LTLIBICONV`, `ICONV_CONST`, defines `HAVE_ICONV`. Dependencies: `lib-link`/`lib-prefix` helpers, host canonicalization, libc/libiconv availability, runtime tests for several platform-specific iconv bugs. Integration role: foundational charset-conversion capability setup reused by gettext and consumers. Risks/study notes: thorough runtime bug screening is the main value here; cross builds fall back to host-based guesses for some platforms.
