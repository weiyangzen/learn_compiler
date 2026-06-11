# Research: sources/binutils-gdb/libdecnumber/config.in

Source group: `group-000516-28ff02cab978`
Grouped report: `Docs/researches/groups/group-000516-28ff02cab978_research.md`

## `sources/binutils-gdb/libdecnumber/config.in`
Purpose: autoconf template for generated configuration headers used by libdecnumber.

Important symbols/configuration:
- Feature-test macros for standard headers: `HAVE_CTYPE_H`, `HAVE_STDINT_H`, `HAVE_STRING_H`, etc.
- Size macros: `SIZEOF_CHAR`, `SIZEOF_INT`, `SIZEOF_LONG`, `SIZEOF_SHORT`, `SIZEOF_VOID_P`.
- Package metadata placeholders: `PACKAGE_*`.
- Endianness macro setup: `WORDS_BIGENDIAN`, with Apple universal-build special case.
- Compatibility fallbacks: `const`, `off_t`.

Dependencies:
- Generated from `configure.ac` via `autoheader`; intended to become a concrete config header during build.

Integration role:
- Feeds platform properties into low-level code such as `host-ieee128.c`, where `WORDS_BIGENDIAN` changes binary layout handling.

Risks:
- Incorrect generated values would cause silent ABI and serialization bugs, especially around endianness and type sizes.
- Apple universal logic shows platform-specific complexity around detecting endianness correctly.

Study notes:
- Among visible files, `WORDS_BIGENDIAN` is the most directly relevant macro because it changes decimal128 conversion behavior.
