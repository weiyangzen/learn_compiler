# Research: sources/binutils-gdb/libiberty/physmem.c

Source group: `group-000524-e0d8c10df1b1`
Grouped report: `Docs/researches/groups/group-000524-e0d8c10df1b1_research.md`

## `sources/binutils-gdb/libiberty/physmem.c`
- Purpose: portable physical-memory probing helpers returning total and available RAM as `double`.
- Important symbols/configuration: `physmem_total`, `physmem_available`; many OS feature probes such as `_SC_PHYS_PAGES`, `HAVE_PSTAT_GETSTATIC`, `HAVE_SYSMP`, `HAVE_GETSYSINFO`, `HAVE_SYSCTL`, `_WIN32`, and `HAVE__SYSTEM_CONFIGURATION`. Optional `DEBUG` builds a local `main`.
- Dependencies: wide set of OS headers and APIs (`sysconf`, `pstat_getstatic`, `sysmp`, `getsysinfo`, `sysctl`, AIX `_system_configuration`, Windows `GlobalMemoryStatusEx`/`GlobalMemoryStatus`), plus `ARRAY_SIZE` from `libiberty.h`.
- Integration role: utility routine for heuristics elsewhere in GNU tooling that need an approximate memory budget without linking platform-specific code directly.
- Risks: `double` loses integer precision for very large memory sizes, though still adequate for coarse heuristics. Some fallbacks are approximate or obsolete, especially Windows `GlobalMemoryStatus` and final `total/4` guess for available memory.
- Study notes: this file is mostly compile-time platform selection rather than runtime abstraction. Returning `0` for unknown total and `total/4` for unknown available memory encodes “best effort” rather than strict accuracy.
