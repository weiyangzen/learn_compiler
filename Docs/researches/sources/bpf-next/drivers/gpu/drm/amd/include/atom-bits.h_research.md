# Research: sources/bpf-next/drivers/gpu/drm/amd/include/atom-bits.h

Source group: `group-001571-40e1fc0c4933`
Grouped report: `Docs/researches/groups/group-001571-40e1fc0c4933_research.md`

## `sources/bpf-next/drivers/gpu/drm/amd/include/atom-bits.h`
Purpose: byte/word/dword extraction helpers for parsing ATOM BIOS data blobs.

Important symbols/configuration:
- `get_u8`, `get_u16`, `get_u32` perform little-endian reads from a `void *bios` buffer using byte indexing and manual composition.
- Convenience macros:
  - `U8/U16/U32(ptr)` read through `ctx->ctx->bios`.
  - `CU8/CU16/CU32(ptr)` read through `ctx->bios`.
  - `CSTR(ptr)` converts a BIOS-relative offset into a string pointer using `ctx->bios`.

Dependencies:
- Requires fixed-width integer types (`uint8_t`, `uint16_t`, `uint32_t`) from prior includes.
- Macros assume a surrounding `ctx` variable with specific member layout; this file does not define those types.

Integration role:
- Core parsing primitive layer for ATOM BIOS tables/scripts; higher-level code can express field extraction compactly via offsets.

Risks:
- No bounds checking on `ptr`; malformed BIOS data or bad offsets can cause out-of-bounds reads.
- Endianness is hardcoded little-endian by byte assembly.
- The `U*`/`CU*` macros are context-sensitive and can be fragile outside expected parser/interpreter call sites.

Study notes:
- `get_u16/get_u32` are compositional, reusing narrower helpers instead of direct casts, which avoids alignment issues.
- Distinction between `ctx->ctx->bios` and `ctx->bios` implies at least two related ATOM parsing contexts are used in the surrounding codebase.
