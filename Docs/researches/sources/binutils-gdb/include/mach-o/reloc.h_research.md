# Research: sources/binutils-gdb/include/mach-o/reloc.h

Source group: `group-000483-4cc5ad98f8fb`
Grouped report: `Docs/researches/groups/group-000483-4cc5ad98f8fb_research.md`

## `sources/binutils-gdb/include/mach-o/reloc.h`
- Purpose: generic Mach-O relocation type IDs, primarily for i386/generic targets.
- Important symbols/config: `BFD_MACH_O_GENERIC_RELOC_*` plus TLV relocation.
- Dependencies/integration: complements architecture-specific relocation headers and generic relocation record format in `external.h`.
- Risks: generic vs architecture-specific relocation namespaces must not be mixed.
- Study notes: small but format-critical; keep it alongside `arm.h`, `arm64.h`, and `x86-64.h` when tracing relocation handling.
