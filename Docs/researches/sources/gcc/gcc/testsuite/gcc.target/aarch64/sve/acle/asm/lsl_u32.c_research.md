# Research: sources/gcc/gcc/testsuite/gcc.target/aarch64/sve/acle/asm/lsl_u32.c

## Purpose
This file checks per-lane logical left shifts for `svuint32_t` data with same-width shift counts. Its 33 wrappers, from `lsl_u32_m_tied1` through `lsl_32_u32_x_untied`, make sure the typed and overloaded `svlsl` spellings lower to the expected AArch64 SVE forms under all three predicate semantics.

## Important APIs/Data Structures
The important APIs are `svlsl_u32_m`, `svlsl_m`, `svlsl_n_u32_m`, `svlsl_u32_z`, `svlsl_z`, `svlsl_n_u32_z`, `svlsl_u32_x`, `svlsl_x`, `svlsl_n_u32_x` and the shift-specific test macros in `test_sve_acle.h`. The core data structures are `svuint32_t` data vectors, `svuint32_t` shift vectors, predicate `p0`, and scalar counts arriving through `w0` for `_n_` overloads.

## Control Flow
The file is structured as three families of wrappers: `_m`, `_z`, and `_x`. Each family tests tied operands, reversed/tied variants that force backend alias handling, untied cases that often require `movprfx`, vector count operands, scalar count splats, and immediate counts `1`, `31`, and `32`.

## Dependencies
Dependencies are `test_sve_acle.h`, the SVE ACLE overload set, and GCC's regex-based body checker under `check-function-bodies "**" "" "-DCHECK_ASM"`. The expected bodies rely on backend support for `lsl` and reverse-form `lslr` selection when operand ordering changes.

## Integration Points
The main integration point is operand tying between the ACLE wrappers and the AArch64 backend. The comments demand not just the correct mnemonic, but also the right choice between direct reuse, `movprfx`, and reverse-form lowering when the destination aliases one of the inputs.

## Risks
This is a text-sensitive regression test. Small allocator or combiner changes can perturb `movprfx` placement or prefer a different but equivalent reverse form, especially around the `32` cases where some widths need a synthesized shift operand instead of an immediate.

## Test/Build Signals
Success means each wrapper body matches its adjacent asm regex under `check-function-bodies "**" "" "-DCHECK_ASM"`. The signal is therefore compile-only, and the notable mnemonics are `lsl`, `mov`, `movprfx`, `lslr`, `add`; there is no runtime check of shifted values.
