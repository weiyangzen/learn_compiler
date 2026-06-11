# Research: sources/binutils-gdb/gdb/gcore.h

Source group: `group-000308-9a83e6627b30`
Grouped report: `Docs/researches/groups/group-000308-9a83e6627b30_research.md`

## `sources/binutils-gdb/gdb/gcore.h`
- Purpose: public declarations for GDB corefile support.
- Important symbols/configuration: `create_gcore_bfd`, `write_gcore_file`, `objfile_find_memory_regions`, `gcore_find_signalled_thread`.
- Dependencies: memory-region callback type and BFD wrapper API.
- Integration role: shared header for targets/architectures that participate in core generation.
- Risks: small interface, but `objfile_find_memory_regions` exposes a fallback policy that callers may depend on.
- Study notes: use this header to find the top-level extension points around `gcore`.
