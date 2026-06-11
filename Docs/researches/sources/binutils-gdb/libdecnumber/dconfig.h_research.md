# Research: sources/binutils-gdb/libdecnumber/dconfig.h

Source group: `group-000517-7ee8c48fcd98`
Grouped report: `Docs/researches/groups/group-000517-7ee8c48fcd98_research.md`

## `sources/binutils-gdb/libdecnumber/dconfig.h`
- Small integration header that selects configuration sources depending on whether libdecnumber is being built inside `libgcc` (`IN_LIBGCC2`) or as a standalone/configured library.
- Important symbols: `IN_LIBGCC2` gates the mode; in libgcc mode it includes `tconfig.h`, `coretypes.h`, and `tm.h`, and derives `WORDS_BIGENDIAN` from predefined compiler macros `__FLOAT_WORD_ORDER__` and `__ORDER_BIG_ENDIAN__`. Otherwise it includes generated `config.h`.
- Dependencies are tight and mode-specific: the libgcc path depends on GCC internal headers and compiler predefined macros; the standalone path depends on Autoconf output from `configure`.
- Integration role: this header normalizes endianness/configuration access for decNumber sources across two build systems, avoiding unconditional dependence on generated `config.h` when built as part of GCC runtime internals.
- Risks and study notes: endianness can be sourced differently between modes (`config.h` vs compiler macro test), so mismatches are a possible portability/debugging hotspot. This file is a key clue when the same decNumber code behaves differently in standalone builds versus libgcc-integrated builds.
