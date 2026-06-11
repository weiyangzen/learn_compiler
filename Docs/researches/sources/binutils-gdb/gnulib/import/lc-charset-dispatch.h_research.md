# Research: sources/binutils-gdb/gnulib/import/lc-charset-dispatch.h

Source group: `group-000421-276eadc879a8`
Grouped report: `Docs/researches/groups/group-000421-276eadc879a8_research.md`

## `sources/binutils-gdb/gnulib/import/lc-charset-dispatch.h`
Declares the `enc_t` classification enum and `locale_encoding_classification(void)` when `GNULIB_defined_mbstate_t` is set. Dependency is `<wchar.h>` plus the same config macro used by the implementation. Integration role is a narrow internal/public interface for encoding-based dispatch. Study note: callers must be prepared for the entire API to disappear at preprocess time if mbstate support is unavailable.
