# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atom-types.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atom-types.h`
Purpose: small compatibility header mapping ATOM-specific legacy type names onto kernel-style fixed-width integers and defining endianness configuration.

Important symbols/configuration:
- Typedefs:
  - `USHORT` -> `uint16_t`
  - `ULONG` -> `uint32_t`
  - `UCHAR` -> `uint8_t`
- `ATOM_BIG_ENDIAN` is set only if not already defined:
  - `1` when `__BIG_ENDIAN` is defined
  - otherwise `0`

Dependencies:
- Assumes fixed-width integer typedefs are already available from prior includes.

Integration role:
- Provides a narrow ABI/type normalization layer for older ATOM code and data-structure definitions that use legacy names.
- Endianness macro can be consumed by other ATOM parsing/serialization code.

Risks:
- Endianness detection depends on `__BIG_ENDIAN`, which is toolchain/environment-specific.
- `ULONG` is fixed to 32 bits here, which intentionally differs from LP64 C expectations; callers must treat it as protocol/firmware type, not native C `unsigned long`.

Study notes:
- The comment explicitly frames this as synchronization between ATOM and kernel types.
- The file is foundational but intentionally small; its main value is keeping legacy firmware-oriented code portable inside the kernel tree.
