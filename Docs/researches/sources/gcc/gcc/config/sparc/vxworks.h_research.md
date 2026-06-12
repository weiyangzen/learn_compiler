# Research: sources/gcc/gcc/config/sparc/vxworks.h

## Purpose
This header retargets the SPARC backend to the VxWorks runtime environment. It overrides preprocessor builtins, driver specs, profiler hooks, exception-data policy, stack-checking parameters, and long-double sizing to align SPARC code generation with VxWorks expectations.

## Important APIs/Data Structures
- `TARGET_OS_CPP_BUILTINS()` defines `__sparc` and `CPU=SIMSPARCSOLARIS`, then delegates to `VXWORKS_OS_CPP_BUILTINS ()`.
- `SUBTARGET_OVERRIDE_OPTIONS`, `CPP_SUBTARGET_SPEC`, `LIB_SPEC`, `LINK_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, and `FUNCTION_PROFILER` are all redirected to VxWorks-provided macros.
- `ASM_SPEC` is simplified to PIC selection plus `%(asm_cpu)`.
- `STACK_CHECK_STATIC_BUILTIN`, `STACK_CHECK_PROTECT`, and `SPARC_LONG_DOUBLE_TYPE_SIZE` customize GCC’s stack-probing and type layout behavior.
- The file explicitly undefines `ASM_PREFERRED_EH_DATA_FORMAT`, disabling the SPARC base file’s PC-relative EH preference because VxWorks PIC cannot assume fixed segment gaps.

## Control Flow
Like most OS fragments, this header works by macro override. Once included, later GCC driver and backend code queries the VxWorks replacements instead of the generic SPARC defaults. The only real decision logic is within the new `ASM_SPEC`, which emits `-K PIC` when PIC/PIE modes are active.

## Dependencies
- Depends on VxWorks support macros such as `VXWORKS_OS_CPP_BUILTINS`, `VXWORKS_OVERRIDE_OPTIONS`, `VXWORKS_ADDITIONAL_CPP_SPEC`, `VXWORKS_LIB_SPEC`, `VXWORKS_LINK_SPEC`, `VXWORKS_STARTFILE_SPEC`, `VXWORKS_ENDFILE_SPEC`, and `VXWORKS_FUNCTION_PROFILER`.
- Depends on SPARC base definitions like `FPIE_OR_FPIC_SPEC`, `BITS_PER_WORD`, and the default EH macros being previously defined.

## Integration Points
- Integrates the SPARC base target with the VxWorks driver/runtime contract.
- Changes frontend-visible predefined macros and long-double sizing.
- Changes backend stack-overflow checking semantics, especially for RTP mode where an 8 KB reserve is documented.
- Removes the base SPARC EH data-format preference specifically for VxWorks PIC layout constraints.

## Risks
- The file assumes the VxWorks macro suite is available and internally consistent; missing definitions would break target composition.
- Undefining `ASM_PREFERRED_EH_DATA_FORMAT` is subtle but important. If another layer reintroduces a conflicting definition, EH encodings may become invalid for VxWorks PIC.
- Long-double size changes are ABI-sensitive and can affect libraries and debug info.

## Test/Build Signals
- Correct builds should show VxWorks startup/end files and link specs in the driver command lines.
- PIC and exception tests are important because this file modifies both assembler PIC flags and EH data-format policy.
- Stack-checking tests should confirm probing behavior and the reserved protection size expected by VxWorks RTP mode.
