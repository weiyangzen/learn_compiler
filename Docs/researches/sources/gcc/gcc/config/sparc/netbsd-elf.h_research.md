# Research: sources/gcc/gcc/config/sparc/netbsd-elf.h

## Purpose
This header configures GCC for NetBSD SPARC and SPARC64 ELF targets, including builtins, ABI type fixes, dual-format linker specs, default code model and CPU policy, and optional bi-arch support.

## Important APIs/Data Structures
- Builtin and subtarget spec macros `TARGET_OS_CPP_BUILTINS` and `CPP_SUBTARGET_SPEC`.
- Dual-ABI driver fragments `CC1_SPEC32`, `CC1_SPEC64`, `LINK_ARCH32_SPEC`, `LINK_ARCH64_SPEC`, `LINK_ARCH_SPEC`, and `SUBTARGET_EXTRA_SPECS`.
- ABI defaults such as `SIZE_TYPE`, `PTRDIFF_TYPE`, `SPARC_LONG_DOUBLE_TYPE_SIZE`, `TARGET_DEFAULT`, and `SPARC_DEFAULT_CMODEL`.
- Label/assembler helpers `LOCAL_LABEL_PREFIX`, `ASM_GENERATE_INTERNAL_LABEL`, `USER_LABEL_PREFIX`, and `ASM_SPEC`.

## Control Flow
The header first publishes NetBSD/SPARC predefines and corrects ABI type macros. It then selects target defaults depending on whether the configured CPU default is a 64-bit v9-style platform. In bi-arch configurations it wires `CC1_SPEC` and multilib defaults based on `DEFAULT_ARCH32_P`; otherwise it locks the compiler to the configured default ABI. Linker specs choose ELF32 versus ELF64 explicitly and pass the NetBSD-specific link fragment through extra specs.

## Dependencies
It depends on generic NetBSD target macros (`NETBSD_OS_CPP_BUILTINS_ELF`, `NETBSD_CPP_SPEC`, `NETBSD_LINK_SPEC_ELF`) and on SPARC base configuration state such as `TARGET_CPU_DEFAULT` and `SPARC_BI_ARCH`.

## Integration Points
This is the OS overlay used for NetBSD SPARC family targets. It coordinates the GCC driver, preprocessor, and ABI layer but leaves core instruction selection to the shared SPARC backend.

## Risks
The file contains multiple nested ABI/default-mode branches, so errors can affect only one configured default or one multilib path. Incorrect `long double`, pointer-difference, or linker-format choices would break NetBSD ABI compatibility.

## Test/Build Signals
Relevant checks include predefined macro tests for 32-bit and 64-bit modes, `-m32`/`-m64` driver behavior, correct linker emulation selection, and NetBSD ABI regression tests for type sizes and startup/link specs.
