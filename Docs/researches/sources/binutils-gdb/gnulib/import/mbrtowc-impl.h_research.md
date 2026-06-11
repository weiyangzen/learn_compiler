# Research: sources/binutils-gdb/gnulib/import/mbrtowc-impl.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/mbrtowc-impl.h`
Core implementation body for gnulib-defined `mbrtowc`/`mbrtoc32` when gnulib owns `mbstate_t`. It manages a 4-byte buffered state format, handles the special `s == NULL` reset case, dispatches on locale encoding via `locale_encoding_classification`, includes the UTF-8 fast path, and otherwise uses `mbtowc_with_lock` plus encoding-specific incomplete/invalid heuristics for legacy multibyte encodings. The study-critical risk is the explicit assumption set documented in code: state-independent encodings, max 4 bytes per character, and custom interpretation of `mbstate_t`.
