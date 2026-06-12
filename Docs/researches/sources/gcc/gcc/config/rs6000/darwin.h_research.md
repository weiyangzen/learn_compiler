# Research: sources/gcc/gcc/config/rs6000/darwin.h

## Purpose
This header defines the RS/6000 PowerPC target configuration for Darwin/Mac OS X. It adapts the backend from its AIX-like roots to Mach-O, Darwin runtime/linker conventions, Darwin-specific register use, startup objects, alignment rules, and Objective-C/C++ runtime constraints.

## Important APIs/Data Structures
- ABI and object-format selectors: `DEFAULT_ABI`, `TARGET_OBJECT_FORMAT`, `TARGET_HAS_TOC`, and `PTRDIFF_TYPE`.
- Preprocessor and option hooks: `TARGET_OS_CPP_BUILTINS()`, `SUBTARGET_OVERRIDE_OPTIONS`, and `C_COMMON_OVERRIDE_OPTIONS`.
- Driver specs: `LIB_SPEC`, `CC1_SPEC`, `DARWIN_ARCH_SPEC`, `DARWIN_SUBARCH_SPEC`, `DARWIN_CRT1_SPEC`, `DARWIN_CRT2_SPEC`, `DARWIN_CRT3_SPEC`, `DARWIN_DYLIB1_SPEC`, `DARWIN_BUNDLE1_SPEC`, and `ENDFILE_SPEC`.
- Register and frame customizations: `FIXED_R2`, `FIXED_R13`, `HARD_FRAME_POINTER_REGNUM`, `RS6000_PIC_OFFSET_TABLE_REGNUM`, `FIRST_SAVED_GP_REGNO`, `STACK_BOUNDARY`, `RS6000_STARTING_FRAME_OFFSET`, and `STACK_DYNAMIC_OFFSET`.
- Darwin-specific assembly behavior: `TARGET_ASM_FILE_START`, `REGISTER_NAMES`, `GLOBAL_ASM_OP`, label formatting, NOP alignment emission, and anchor hooks.
- Feature gating and library assumptions: `RS6000_DEFAULT_LONG_DOUBLE_SIZE`, `TARGET_FIX_AND_CONTINUE`, `OS_MISSING_ALTIVEC`, and `TARGET_LIBC_HAS_FUNCTION`.

## Control Flow
Most behavior is expressed through spec strings and macros that branch on options like `m64`, `mkernel`, `static`, `pg`, `shared-libgcc`, `mmacosx-version-min`, and long-double mode. `TARGET_OS_CPP_BUILTINS()` chooses 32-bit or 64-bit PowerPC predefined macros. `C_COMMON_OVERRIDE_OPTIONS` disables `__cxa_get_exception_ptr` for older deployment targets and suppresses builtins for kernel builds. Frame-offset macros depend on `cfun` and `crtl`, mirroring the AIX pattern.

## Dependencies
- Darwin support helpers such as `darwin_cpp_builtins`, `darwin_rs6000_override_options`, `rs6000_darwin_file_start`, `darwin_fix_and_continue`, `darwin_libc_has_function`, `darwin_asm_output_anchor`, and `darwin_use_anchors_for_symbol_p`.
- Generic Darwin spec fragments like `DARWIN_CC1_SPEC` and `DARWIN_EXTRA_SPECS`.
- RS/6000 backend state such as `TARGET_64BIT`, `flag_mkernel`, `flag_apple_kext`, `cfun`, and `crtl`.

## Integration Points
This file is the core Darwin/PowerPC target layer used by driver specs, the preprocessor, assembler emission, and ABI-sensitive backend code. Version-specific Darwin fragments and biarch fragments stack on top of it.

## Risks
- The file mixes driver specs, ABI constants, and runtime deployment-version logic; a local change can affect compile, link, and runtime behavior together.
- Darwin deployment-target logic is version-sensitive and difficult to validate without historical SDK/runtime combinations.
- Mach-O naming and register conventions are user-visible ABI, so edits can break interop with system objects or debug tools.

## Test/Build Signals
Signals include correct Mach-O output, expected predefined PowerPC macros, correct startup-object selection across deployment targets, valid PIC defaults, and stable kernel-versus-userland behavior in Darwin-specific target tests.
