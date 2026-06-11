# Research: sources/bpf-next/drivers/gpu/drm/radeon/atom-types.h

Source group: `group-001770-172f0966dba1`
Grouped report: `Docs/researches/groups/group-001770-172f0966dba1_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/atom-types.h`
- Minimal type-alias header aligning ATOM parser code with kernel integer types.
- Defines `USHORT`, `ULONG`, `UCHAR` and derives `ATOM_BIG_ENDIAN` from `__BIG_ENDIAN` unless already provided.
- Integration role: compatibility shim for older AtomBIOS code style and cross-platform parser logic.
- Study note: endianness selection is compile-time only; real parsing still relies on helper code like `atom-bits.h` to interpret BIOS data consistently.
