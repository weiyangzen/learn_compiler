# Research: sources/binutils-gdb/readline/readline/rlmbutil.h

Source group: `group-000591-f544ba1c0c86`
Grouped report: `Docs/researches/groups/group-000591-f544ba1c0c86_research.md`

## `sources/binutils-gdb/readline/readline/rlmbutil.h`
- Purpose: multibyte/wide-character capability detection and utility interface.
- Important symbols: `HANDLE_MULTIBYTE`; `WCHAR_T`, `MBRTOWC`, `WCRTOMB`; cursor movement macros `MB_NEXTCHAR` / `MB_PREVCHAR`; width helpers `WCWIDTH`, `IS_COMBINING_CHAR`; exported internal helpers like `_rl_find_prev_mbchar`, `_rl_read_mbchar`, `_rl_char_value`.
- Dependencies: wide-char/locale headers gated by autoconf macros; depends on `rlstdc.h` and public variable `rl_byte_oriented`.
- Integration role: lets editing/search/display code operate correctly in byte-oriented or multibyte locales with a uniform interface.
- Risks: behavior depends on many probe macros and libc quality; fallback fake `mbstate_t` path is fragile; width logic is partly inline and partly delegated to libc, so display correctness may vary by platform.
- Study notes: important for tracing how cursor movement and search differ under UTF-8 versus byte mode.
