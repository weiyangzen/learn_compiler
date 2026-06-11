# Research: sources/binutils-gdb/gnulib/import/mbsrtowcs-impl.h

Source group: `group-000424-1442fe422ee9`
Grouped report: `Docs/researches/groups/group-000424-1442fe422ee9_research.md`

## `sources/binutils-gdb/gnulib/import/mbsrtowcs-impl.h`
Shared implementation template for wide-string conversion functions like `mbsrtowcs` and related variants. It iterates through the source string, computes bounded source availability with an optimized `strnlen1` pattern, calls macro-supplied `MBRTOWC`, updates `*srcp` only in the storing variant, and preserves caller state by copying `mbstate_t` when `dest == NULL`. Integration is template-based via `FUNC`, `DCHAR_T`, `INTERNAL_STATE`, and `MBRTOWC`; the main risk is that bad input returns `EILSEQ` while leaving `*srcp` at the faulting position.
