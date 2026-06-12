# Research: sources/gcc/gcc/config/i386/vxworks.h

## Purpose
This header defines i386/x86-64 target customizations for VxWorks. It adapts GCC's x86 target defaults to VxWorks ABI, preprocessor, profiling, library/spec, CPU-macro, and stack-checking requirements, with a major split between older GNU-based environments and newer LLVM/ELF VxWorks 7 environments.

## Important APIs/Data Structures
Important macros include `VXWORKS_PERSONALITY`, `ASM_OUTPUT_ALIGNED_BSS`, `TARGET_SUBTARGET_DEFAULT`, `PTRDIFF_TYPE`, `SIZE_TYPE`, `DEBUGGER_REGNO`, `TARGET_OS_CPP_BUILTINS`, `CPP_SPEC`, `CC1_SPEC`, `LIB_SPEC`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `SUBTARGET_OVERRIDE_OPTIONS`, `FUNCTION_PROFILER`, `STACK_CHECK_STATIC_BUILTIN`, and `STACK_CHECK_PROTECT`. It also defines helper macros `VX_CPUDEF` and `VX_CPUVDEF` that emit CPU and CPU-variant preprocessor builtins.

## Control Flow
The file first branches on `TARGET_VXWORKS7`, choosing an LLVM personality for newer systems and a Solaris-like legacy configuration path for older ones. `TARGET_OS_CPP_BUILTINS` then contains a substantial macro-level decision tree that defines different CPU macros based on `TARGET_64BIT` and `TARGET_CPU_P(...)` checks, including a VxWorks 7 fallback to `PENTIUM4` when no newer CPU match is selected.

## Dependencies
This header depends heavily on VxWorks support macros from shared VxWorks configuration headers, along with i386 backend symbols such as `debugger64_register_map`, `svr4_debugger_register_map`, `TARGET_CPU_P`, and target defaults like `TARGET_64BIT_DEFAULT`. It also depends on the GCC specs mechanism for `CPP_SPEC`, `CC1_SPEC`, linker specs, and startup files.

## Integration Points
The file plugs directly into GCC target configuration, preprocessor builtin emission, debug register mapping, profiler emission, and stack checking. It also references VxWorks common spec macros, so it participates in a broader OS-target configuration stack rather than standing alone.

## Risks
The CPU builtin-selection ladder is the densest risk area because it encodes compatibility policy for many processor generations and differs across VxWorks eras. The `TARGET_VXWORKS7` split also means regressions can hide in older or newer paths depending on which environment is regularly tested. Stack-protection sizing and EH/PIE assumptions are additional platform-sensitive points.

## Test/Build Signals
The explicit comments around ABI differences, the `TARGET_VXWORKS7` branch, overridden specs, and stack-check constants are the main signals. Validation requires target-specific preprocessing tests, spec-file tests, debugger-reg mapping checks, and compile/link coverage for both legacy and VxWorks 7 configurations.
