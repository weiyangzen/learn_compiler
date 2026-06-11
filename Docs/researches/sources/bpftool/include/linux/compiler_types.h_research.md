# Research: sources/bpftool/include/linux/compiler_types.h

Source group: `group-004682-959d840fa78a`
Grouped report: `Docs/researches/groups/group-004682-959d840fa78a_research.md`

## `sources/bpftool/include/linux/compiler_types.h`
Very small indirection header that includes compiler-specific helpers, currently GCC-only via `linux/compiler-gcc.h` when `__GNUC__` is defined. It is the base include consumed by `compiler.h`.

Study note: this is the extensibility point for compiler-family portability.
