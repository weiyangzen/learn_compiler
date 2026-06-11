# Research: sources/binutils-gdb/sim/common/sim-types.h

Source group: `group-000602-397a5e69c891`
Grouped report: `Docs/researches/groups/group-000602-397a5e69c891_research.md`

## `sources/binutils-gdb/sim/common/sim-types.h`
- Purpose: centralizes simulator integer and machine-sized typedefs so common code can compile against target word/address/cell/floating-point widths selected at configure time.
- Important symbols/configuration: `WITH_TARGET_WORD_BITSIZE`, `WITH_TARGET_ADDRESS_BITSIZE`, `WITH_TARGET_CELL_BITSIZE`, and `WITH_TARGET_FLOATING_POINT_BITSIZE` choose `unsigned_word`, `address_word`, `cell_word`, and `fp_word`; `PRI*` macros derive matching `printf` format fragments.
- Dependencies: includes `<stdint.h>` and `symcat.h`; hard-errors when `SIM_COMMON_BUILD` is defined because this header depends on target-specific configure constants.
- Integration role: this header defines the scalar ABI that tracing, memory, and syscall code use when moving values between host-side framework code and target-visible types.
- Risks: type availability is compile-time conditional with no fallback if a width macro is unset or unsupported; `unsigned128`/`signed128` are simple structs, not arithmetic types, so callers must not assume native 128-bit behavior.
- Study notes: `UNSIGNED32/64` and `SIGNED32/64` normalize literal suffixes across MSVC and non-MSVC builds; `address_word` is explicitly aliased to `unsigned_address`.
