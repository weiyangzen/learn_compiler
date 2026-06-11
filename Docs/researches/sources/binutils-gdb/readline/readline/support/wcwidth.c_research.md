# Research: sources/binutils-gdb/readline/readline/support/wcwidth.c

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/support/wcwidth.c`
- Purpose: bundled Unicode `wcwidth`/`wcswidth` implementation plus CJK-ambiguous-width variants.
- Important symbols: `mk_wcwidth`, `mk_wcswidth`, `mk_wcwidth_cjk`, `mk_wcswidth_cjk`; internal `struct interval` and `bisearch`.
- Dependencies: only `<wchar.h>` and optionally `<wctype.h>` for `__GO32__`.
- Integration role: portable fallback/reference implementation for display-width calculations on systems with poor or absent libc `wcwidth`, complementing multibyte support in `rlmbutil.h`.
- Risks: Unicode tables are snapshot-based and visibly old (comment says Unicode 5.0, 2007); width behavior may diverge from modern terminals and libc implementations; large static interval tables affect maintainability.
- Study notes: the CJK variants intentionally treat East Asian Ambiguous characters as width 2, which is a policy choice rather than universal truth.
