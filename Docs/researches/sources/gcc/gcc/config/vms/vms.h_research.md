# Research: sources/gcc/gcc/config/vms/vms.h

## Purpose
`vms.h` is the common OpenVMS target configuration header for GCC. It defines VMS-specific preprocessor builtins, type and pointer-size policy, target hooks for pragma/include support, debugger and code-section behavior, and a few OS/runtime properties that distinguish VMS from generic Unix targets.

## Important APIs/Data Structures
- Output suffixes:
  - `TARGET_OBJECT_SUFFIX ".obj"`
  - `TARGET_EXECUTABLE_SUFFIX ".exe"`
- OS builtin hook macro: `TARGET_OS_CPP_BUILTINS()`
- Hook wiring:
  - `TARGET_EXTRA_INCLUDES vms_c_register_includes`
  - `REGISTER_TARGET_PRAGMAS() vms_c_register_pragma ()`
  - `C_COMMON_OVERRIDE_OPTIONS vms_c_common_override_options ()`
  - `TARGET_ASM_FUNCTION_SECTION vms_function_section`
- ABI/type macros:
  - `LONG_TYPE_SIZE 32`
  - `ADA_LONG_TYPE_SIZE 64`
  - `POINTER_SIZE (flag_vms_pointer_size == VMS_POINTER_SIZE_NONE ? 32 : 64)`
  - `POINTERS_EXTEND_UNSIGNED 0`
  - `SIZE_TYPE "unsigned int"`
  - `PTRDIFF_TYPE` conditional on pointer mode
  - `SIZETYPE` conditional on pointer mode
- Debug/runtime macros:
  - `DWARF2_ADDR_SIZE 8`
  - `MATH_LIBRARY ""`
  - `VMS_DEBUG_MAIN_POINTER "TRANSFER$BREAK$GO"`
  - `TARGET_LIBC_HAS_FUNCTION no_c99_libc_has_function`

## Control Flow
- This header drives control indirectly through macro expansion.
- `TARGET_OS_CPP_BUILTINS()` runs during preprocessing setup and defines:
  - `vms` / `VMS`,
  - `system=vms`,
  - `__int64=long long`,
  - pointer-size macros such as `__INITIAL_POINTER_SIZE`,
  - `__LONG_POINTERS` when effective pointer size is 64,
  - integer-valued `__CRTL_VER` and `__VMS_VER`.
- During front-end initialization, GCC uses the registered VMS pragma hook and extra-include hook from this header.
- During target setup and code emission, GCC reads the pointer/type macros and section hook definitions to shape ABI and emitted debug data.

## Dependencies
- Depends on the implementation functions declared in `vms-protos.h`, especially `vms_c_register_pragma`, `vms_c_register_includes`, `vms_c_common_override_options`, `vms_c_get_crtl_ver`, `vms_c_get_vms_ver`, and `vms_function_section`.
- Depends on `flag_vms_pointer_size` and `enum vms_pointer_size` from the VMS option layer.
- Assumes `SUBTARGET_OS_CPP_BUILTINS()` is supplied by lower-level target variants.

## Integration Points
- Bridges the generic GCC target system to the VMS-specific support files `vms-c.cc` and `vms.cc`.
- Defines the user-visible predefined macro surface for VMS compilations.
- Aligns debug-information behavior with VMS assembler/linker expectations via fixed 8-byte DWARF addresses.

## Risks
- Pointer-size handling is intentionally nonstandard: effective hardware addresses are 64-bit but default language pointers may begin as 32-bit semantics. Mismatches here can destabilize ABI, predefined macros, and library binding simultaneously.
- `PTRDIFF_TYPE` and `SIZETYPE` differ depending on pointer mode, so consumers must stay synchronized with front-end and library expectations.
- The header encodes the assumption that VMS supports only one code section for functions; divergence in toolchain capabilities would require coordinated changes.

## Test/Build Signals
- Preprocessor signal: compile tests can validate emitted builtins like `__INITIAL_POINTER_SIZE`, `__CRTL_VER`, and `__VMS_VER`.
- ABI signal: pointer-size option tests should verify `sizeof(void *)`, `ptrdiff_t`, and debug-info address width behavior together.
- Front-end signal: VMS pragma and include-module tests indirectly validate the hook wiring established here.
