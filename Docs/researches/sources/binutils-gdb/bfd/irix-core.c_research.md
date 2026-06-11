# Research: sources/binutils-gdb/bfd/irix-core.c

Source group: `group-000139-4e0d5ded2a42`
Grouped report: `Docs/researches/groups/group-000139-4e0d5ded2a42_research.md`

## `sources/binutils-gdb/bfd/irix-core.c`
- Purpose: BFD backend for IRIX core files, including 32-bit and 64-bit variants.
- Important symbols/configuration: `sgi_core_struct` stores signal and command; `do_sections`/`do_sections64` walk `vmap` entries and materialize `.data`, `.stack`, optional `.mapfile`; `irix_core_core_file_p` validates `coreout` magic/version, loads section maps, requires GP/FP/special register descriptors to be contiguous, then creates a combined `.reg` section and sets `bfd_arch_mips`.
- Dependencies: `<core.out.h>`, BFD section/seek/read APIs, IRIX `coreout`, `vmap`, and `idesc` structures.
- Integration role: native core parser that converts IRIX’s descriptor-rich core format into BFD sections and standard core callbacks.
- Risks: rejects noncontiguous register storage entirely; only selected `v_type` mappings become sections, so unsupported mappings are silently skipped.
- Study notes: the combined `.reg` section is assembled purely by file contiguity check, not by semantic restructuring.
