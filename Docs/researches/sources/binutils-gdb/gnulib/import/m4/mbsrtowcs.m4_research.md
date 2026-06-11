# Research: sources/binutils-gdb/gnulib/import/m4/mbsrtowcs.m4

Source group: `group-000423-5a624366d322`
Grouped report: `Docs/researches/groups/group-000423-5a624366d322_research.md`

## `sources/binutils-gdb/gnulib/import/m4/mbsrtowcs.m4`
Purpose: test whether `mbsrtowcs` exists and handles partial-state conversions correctly. Important symbols: `gl_FUNC_MBSRTOWCS`, `gl_MBSRTOWCS_WORKS`, `HAVE_MBSRTOWCS`, `REPLACE_MBSRTOWCS`. Dependencies: `gl_WCHAR_H_DEFAULTS`, `AC_TYPE_MBSTATE_T`, `gl_MBSTATE_T_BROKEN`, locale probes, `mbrtowc`, `mbsinit`. Integration role: ensures wide-string bulk conversion stays aligned with gnulib’s reinterpreted `mbstate_t` model and works in non-initial states. Risks: runtime correctness checks depend on several locales and cross-build guesses; failures on HP-UX, Solaris, mingw are hardcoded expectations. Study notes: the most interesting probe is the NULL-destination case plus continuation from an incomplete prior state.
