# Chunk Research: chunk_8df740a011f4_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_sh_mask.h`  
Line range: 32983-33080

## Scope and Purpose

This chunk is the final slice of the generated AMD BIF 5.1 register bitfield mask header. It completes field definitions for `PSX81_PIF0_LANE6_OVRD2`, defines the full visible mask/shift set for `PSX81_PIF0_LANE7_OVRD` and `PSX81_PIF0_LANE7_OVRD2`, and closes the `BIF_5_1_SH_MASK_H` include guard.

There are no C functions, structs, enums, storage objects, or executable statements here. The exported surface is a set of preprocessor constants used by AMDGPU code to compose or decode register values for PCIe/BIF physical interface lane override registers.

## APIs and Constants

The chunk exposes macro pairs of the form `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.

Visible register-field groups:

- `PSX81_PIF0_LANE6_OVRD2`: continuation from the previous chunk, covering lane 6 override values from `LINKSPEED_6` through `COEFFICIENT_6`.
- `PSX81_PIF0_LANE7_OVRD`: per-field override enable bits for lane 7. These enable override control for `GANGMODE`, `FREQDIV`, `LINKSPEED`, `TWOSYMENABLE`, `TXPWR`, `TXPGENABLE`, `RXPWR`, `RXPGENABLE`, `ELECIDLEDETEN`, `ENABLEFOM`, `REQUESTFOM`, `RESPONSEMODE`, `REQUESTTRK`, `REQUESTTRN`, `COEFFICIENTID`, `COEFFICIENT`, and `CDREN`, plus `CDREN_OVRD_VAL_7`.
- `PSX81_PIF0_LANE7_OVRD2`: lane 7 override values for `GANGMODE_7`, `FREQDIV_7`, `LINKSPEED_7`, `TWOSYMENABLE_7`, `TXPWR_7`, `TXPGENABLE_7`, `RXPWR_7`, `RXPGENABLE_7`, `ELECIDLEDETEN_7`, `ENABLEFOM_7`, `REQUESTFOM_7`, `RESPONSEMODE_7`, `REQUESTTRK_7`, `REQUESTTRN_7`, `COEFFICIENTID_7`, and `COEFFICIENT_7`.

The paired register address macros are outside this file in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/bif/bif_5_1_d.h`, where `ixPSX81_PIF0_LANE6_OVRD2`, `ixPSX81_PIF0_LANE7_OVRD`, and `ixPSX81_PIF0_LANE7_OVRD2` are defined. Consumers need both the address header and this mask header to perform targeted register read/modify/write operations.

## Control Flow

There is no runtime control flow. The only control structure visible in the chunk is the final preprocessor guard terminator:

- `#endif /* BIF_5_1_SH_MASK_H */`

The effective runtime flow is in consumers that use these constants to build register values. A typical pattern is to clear a field with its `_MASK`, shift a new value by its `__SHIFT`, then write the result to the corresponding `ixPSX81_*` register address.

## State and Data Model

This chunk models hardware register layout as compile-time constants:

- `*_OVRD` masks are mostly one-bit enable flags packed into the low bits of a 32-bit register. For lane 7, bits 0 through 17 cover override enable/value control.
- `*_OVRD2` masks are multi-bit or single-bit lane override values packed into a 32-bit register. For lanes 6 and 7, the value layout is consistent: `GANGMODE` at bits 0-2, `FREQDIV` at bits 3-4, `LINKSPEED` at bits 5-6, one-bit controls at bits 7 and 18-23, power/PG fields at bits 8-17, `COEFFICIENTID` at bits 24-25, and `COEFFICIENT` at bits 26-31.
- The macros are pure integer constants; they do not enforce width checking or value range checking. Callers must mask or validate field values before shifting them into a register word.

No mutable driver state is declared or changed by this chunk. Hardware state is affected only when external AMDGPU code uses these masks and shifts for actual MMIO/register writes.

## Dependencies

Direct dependencies are minimal:

- C preprocessor support for `#define` and include guards.
- The surrounding header context, including the opening `#ifndef`/`#define`, earlier register-field definitions, and generated naming conventions.
- Register address definitions in `bif_5_1_d.h` for the corresponding `ixPSX81_PIF0_LANE*_OVRD*` registers.
- AMDGPU register access helpers outside this chunk, such as read/modify/write paths that combine address macros with field masks and shifts.

The chunk is part of a generated ASIC register description set. Its correctness depends on consistency with hardware register specifications and with adjacent lane definitions in earlier chunks.

## Risks and Edge Cases

- The range starts mid-register: `PSX81_PIF0_LANE6_OVRD2__GANGMODE_6` and `FREQDIV_6` are defined immediately before line 32983. A reader of only this chunk sees the tail of lane 6 but not the full field set.
- Field layouts are hardware ABI data. Any incorrect mask or shift can cause writes to alter the wrong lane override field, potentially affecting PCIe link training, power state behavior, electrical idle detection, FOM/training requests, or receiver/transmitter coefficients.
- The lane 7 `OVRD` register separates override enable bits from the actual values in `OVRD2`. Setting a value field without the matching enable bit, or enabling an override with a stale value, could produce confusing hardware behavior.
- The macros are untyped and do not prevent mixing lane 6 and lane 7 fields, or mixing `OVRD` enable fields with `OVRD2` value fields. Such mistakes compile normally.
- This chunk closes the entire header. Later additions to this generated file would need to be inserted before line 33080; content after the `#endif` would be outside the include guard.

## Unresolved Cross-Chunk References

- The opening include guard and all earlier BIF 5.1 field definitions are in earlier chunks.
- The beginning of `PSX81_PIF0_LANE6_OVRD2` is immediately before this chunk and is required for a complete lane 6 map.
- Definitions for lanes 0-6 `OVRD`/`OVRD2` groups are in earlier chunks and are needed to verify that lane 7 is layout-compatible with the rest of `PSX81_PIF0`.
- Register address macros are in `bif_5_1_d.h`, outside this chunk.
- Actual consumers that read or write these fields are outside this generated mask header, likely in AMDGPU BIF/PCIe initialization, tuning, or diagnostics code.
