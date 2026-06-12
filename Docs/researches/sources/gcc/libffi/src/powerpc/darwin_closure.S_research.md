# Research: sources/gcc/libffi/src/powerpc/darwin_closure.S

## Purpose
This assembly file is the Darwin PowerPC closure entry implementation. It captures incoming GPR/FPR arguments into a synthetic frame, calls the C closure helper, and restores the return value into registers using compact type-indexed code fragments.

## Important APIs/Data Structures
- `_ffi_closure_ASM`
- Return fragments `Lret_type0` and following
- Optional PIC stubs for `_ffi_closure_helper_DARWIN`, `_darwin64_struct_ret_by_value_p`, and `_darwin64_pass_struct_floats`
- Stack layout macros such as `SAVE_SIZE`, `PARENT_PARM_BASE`, `FP_SAVE_BASE`

## Control Flow
The entry stub saves LR, allocates an aligned closure frame, copies GPR3-GPR10 into the parent-parameter area, spills FPR1-FPR13 into the frame, and calls the C closure helper with the closure context in `r11`, result buffer, saved GPR area, and saved FPR area. The helper returns an `ffi_type *`; the assembly extracts its `type` field, indexes a fixed-width jump table, and executes a 4-instruction epilogue fragment that loads the correct return registers before the common finish sequence restores the frame.

## Dependencies
- Includes `ffi.h` in assembly mode.
- Calls `_ffi_closure_helper_DARWIN` and, on older Darwin environments, PIC symbol stubs.
- The returned `ffi_type` layout offsets are hardcoded with `FFI_TYPE_TYPE` and `FFI_TYPE_ELEM`.

## Integration Points
- Works with Darwin closure trampolines written in `ffi_prep_closure_loc`.
- The saved-frame layout must match `ffi_closure_helper_common` in `ffi_darwin.c`.
- Return fragments rely on generic `ffi_type` numbering and PowerPC register return conventions.

## Risks
- The file warns that changes to `ffi_type` are dangerous because field offsets are embedded directly in assembly.
- Fixed-width return fragments make the type dispatch table brittle.
- Darwin version differences require optional PIC stub generation, adding another platform seam.

## Test/Build Signals
- Closure-only functionality means ordinary outbound FFI tests will not cover this file.
- The hardcoded `ffi_type` offsets and return fragment table make ABI regression tests for each scalar/FP category especially useful.
