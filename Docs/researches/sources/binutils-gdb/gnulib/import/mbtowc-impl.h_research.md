# Research: sources/binutils-gdb/gnulib/import/mbtowc-impl.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/mbtowc-impl.h`
Defines `mbtowc` on top of `mbrtowc`. It resets a local `mbstate_t`, delegates to `mbrtowc`, converts both incomplete and invalid results into `EILSEQ`/`-1`, and preserves the legacy `mbtowc` return convention of `0` for NUL and byte count otherwise. Integration note: this intentionally discards statefulness, matching the comment that state-dependent encodings are not supported here.
