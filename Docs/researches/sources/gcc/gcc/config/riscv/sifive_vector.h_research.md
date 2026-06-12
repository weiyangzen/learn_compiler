# Research: sources/gcc/gcc/config/riscv/sifive_vector.h

## Purpose
This is the public SiFive custom vector include file. It publishes SiFive-specific intrinsic feature macros and currently piggybacks on the generic RVV header to obtain the actual type/intrinsic declarations.

## Important APIs/Data Structures
- Feature macros: `__riscv_intrinsic_xsfvcp`, `__riscv_intrinsic_xsfvfnrclipxfqf`, `__riscv_intrinsic_xsfvqmaccdod`, `__riscv_intrinsic_xsfvqmaccqoq`.
- Includes `<riscv_vector.h>` as a temporary implementation strategy.
- No local functions, structs, or enums are defined.

## Control Flow
- Pure preprocessor flow: define SiFive feature macros, then include the generic RVV header.
- The comment documents an intentional compromise: there is not yet a dedicated pragma/include path for only SiFive vector intrinsics.

## Dependencies
- Depends directly on `riscv_vector.h` and therefore on the generic RVV pragma-based intrinsic generator.
- Implicitly depends on the SiFive builtin tables and `function_base` implementations so that the generic vector machinery actually provides SiFive-specific declarations.

## Integration Points
- Frontend entry point for code using SiFive custom vector extensions.
- Macro definitions give user code a way to probe for SiFive intrinsic groups.
- The include-level reuse of `riscv_vector.h` couples this header to generic RVV declaration generation.

## Risks
- The `TODO` is substantive: including the full RVV header may expose more than strictly necessary and makes the SiFive API surface dependent on generic vector-header behavior.
- Feature macros can drift from actual builtin availability if the backend registration changes independently.

## Test/Build Signals
- Inclusion tests should verify both that SiFive macros are defined and that expected intrinsics are visible.
- Because this header layers on top of `riscv_vector.h`, RVV header regressions can break SiFive users even if SiFive-specific files are unchanged.
