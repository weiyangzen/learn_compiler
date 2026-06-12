# Research: sources/gcc/gcc/config/i386/netbsd-elf.h

## Purpose
This header specializes the i386 ELF target for NetBSD. It defines OS builtins, spec fragments, linker behavior, type-layout choices, profiling hooks, assembler comment/app markers, debugger register numbering, and alias emission.

## Important APIs/Data Structures
Important macros include `TARGET_OS_CPP_BUILTINS`, `SUBTARGET_EXTRA_SPECS`, `LINK_SPEC`, `NETBSD_ENTRY_POINT`, `CPP_SPEC`, `SIZE_TYPE`, `PTRDIFF_TYPE`, `ASM_APP_ON`, `ASM_APP_OFF`, `ASM_COMMENT_START`, `DEBUGGER_REGNO`, `NO_PROFILE_COUNTERS`, `FUNCTION_PROFILER`, `ASM_OUTPUT_DEF`, `TARGET_GAS`, `DEFAULT_PCC_STRUCT_RETURN`, and `HAVE_ENABLE_EXECUTE_STACK`.

## Control Flow
The driver uses NetBSD-specific `CPP_SPEC` and `LINK_SPEC`, while profiling emission branches on `flag_pic` to choose between `__mcount@PLT` and `__mcount`. Preprocessor control also routes builtins through `NETBSD_OS_CPP_BUILTINS_ELF`.

## Dependencies
This file depends on NetBSD shared macros like `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`, and `NETBSD_OS_CPP_BUILTINS_ELF`, plus generic GCC helpers such as `assemble_name`. It also relies on the standard SVR4 debugger register map.

## Integration Points
The header layers NetBSD/i386 policy on top of generic ELF and i386 behavior. It touches the driver, assembler output, profiler insertion, type-model compatibility, and executable-stack support.

## Risks
Type definitions must agree with NetBSD system headers, so ABI drift is a real risk. The profiling hook and alias-emission macros also affect emitted assembly directly, making them sensitive to assembler and runtime expectations.

## Test/Build Signals
Signals include driver-spec tests, NetBSD cross-builds, profiler code-generation tests with and without PIC, and compile-time type-layout checks against system headers. Alias-emission and executable-stack tests are useful secondary coverage.
