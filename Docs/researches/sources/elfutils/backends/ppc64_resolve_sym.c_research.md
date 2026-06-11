# Research: sources/elfutils/backends/ppc64_resolve_sym.c

Source group: `group-004704-2be55983f4f9`
Grouped report: `Docs/researches/groups/group-004704-2be55983f4f9_research.md`

## `sources/elfutils/backends/ppc64_resolve_sym.c`
Purpose: resolves PPC64 symbol values through `.opd` function descriptors. Important symbols: `ppc64_resolve_sym_value`, `fd_addr`, `fd_data`, and `elf64_xlatetom` to extract the first `Elf64_Addr` from a 3-word descriptor. Integration role: post-processes symbol values so function symbols point at entry code instead of descriptor slots; risk is that it only works when `.opd` metadata was found during init and the queried address lies inside that section.
