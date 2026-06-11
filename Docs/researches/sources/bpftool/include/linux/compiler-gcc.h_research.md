# Research: sources/bpftool/include/linux/compiler-gcc.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/compiler-gcc.h`
GCC-specific compiler helper definitions layered under `compiler.h`. It defines `GCC_VERSION`, `fallthrough`, `__compiletime_error`, `__must_be_array`, `__noreturn`, and `__printf`.

Study note: this header supplies the low-level attributes that power higher-level compile-time macros elsewhere; `__must_be_array` is especially relevant for `ARRAY_SIZE` misuse detection.
