# Research: sources/gcc/gcc/config/m68k/m68kemb.h

## Purpose
`m68kemb.h` defines an "embedded" m68k target profile layered on top of `m68k.h`. It narrows the runtime assumptions toward bare-metal or linker-script-managed systems by adjusting scalar type ABI details, return-value handling, builtins, library selection, and startup-file behavior.

## Important APIs/Data Structures
- ABI type overrides: `PTRDIFF_TYPE "long int"` and `SIZE_TYPE "long unsigned int"`.
- Layout/compatibility knobs: `PCC_BITFIELD_TYPE_MATTERS 1` and `DEFAULT_PCC_STRUCT_RETURN 0`.
- Return-value overrides: `FUNCTION_VALUE`, `LIBCALL_VALUE(MODE) m68k_libcall_value(MODE)`, `FUNCTION_VALUE_REGNO_P`, and `NEEDS_UNTYPED_CALL 1`.
- Target builtins: `TARGET_OS_CPP_BUILTINS()` defines `__embedded__`.
- Driver/runtime specs: `LIB_SPEC "-lc"` and empty `STARTFILE_SPEC`.

## Control Flow
- The header is meant to be included after the base target header, then selectively overrides ABI defaults for the embedded environment.
- Function result selection is redirected away from the base `D0`-only macro to `m68k_libcall_value`, allowing either `D0` or `FP0` depending on mode and FPU settings.
- Small aggregates are configured to return in registers by setting `DEFAULT_PCC_STRUCT_RETURN` to `0`, diverging from stricter PCC/SVR4 memory-return conventions.
- Driver behavior is simplified: the linker always gets `-lc`, and startup objects are omitted so that crt0 can come from a linker script or external environment.

## Dependencies
- Requires `m68k.h` definitions for register names such as `D0_REG` and `FP0_REG`, plus the `TARGET_68881` predicate.
- Uses the `m68k_libcall_value` implementation from `m68k.cc`.
- Assumes GCC driver/spec infrastructure will interpret `LIB_SPEC` and `STARTFILE_SPEC`.

## Integration Points
- The header directly alters the function ABI used by code generation, especially for floating-point returns and structure returns.
- The `__embedded__` builtin lets user code and headers detect this target personality at preprocess time.
- The omission of start files integrates with embedded link flows that centralize reset vectors and crt objects in linker scripts instead of the GCC default startup sequence.

## Risks
- Changing structure-return policy and result-register acceptance makes this profile ABI-incompatible with profiles that expect PCC-style memory returns.
- `FUNCTION_VALUE_REGNO_P` allows both `D0` and `FP0`, which is why `NEEDS_UNTYPED_CALL` is forced on; mismatched callers without this awareness could mis-handle return values.
- The bitfield compatibility choice is motivated by 68000 and `-mnobitfield` behavior; changing it would trade one class of compatibility issue for another.
- Empty `STARTFILE_SPEC` is correct only when the surrounding toolchain or linker script truly supplies startup code.

## Test/Build Signals
- The comments explicitly explain why bitfield and structure-return settings were chosen, which signals known ABI pressure points.
- The header is small but high-impact: successful builds would still compile even if semantics were wrong, so ABI-oriented tests are more important than compile-only checks.
- Because it references `m68k_libcall_value`, build errors would surface quickly if the base backend and this profile drifted apart.
- No local tests are present; validation depends on embedded target link flows and calling-convention regression coverage.
