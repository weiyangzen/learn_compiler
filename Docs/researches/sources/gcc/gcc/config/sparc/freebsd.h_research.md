# Research: sources/gcc/gcc/config/sparc/freebsd.h

## Purpose
This header configures GCC for SPARC64 FreeBSD ELF targets by overriding builtins, defaults, specs, and ABI details to match FreeBSD's runtime and object model.

## Important APIs/Data Structures
- Spec fragments `SUBTARGET_EXTRA_SPECS`, `ASM_SPEC`, `LINK_SPEC`, and `ENDFILE_SPEC`.
- CPU macro hook `FBSD_TARGET_CPU_CPP_BUILTINS`.
- ABI defaults `TARGET_DEFAULT`, `SPARC_DEFAULT_CMODEL`, `SPARC_LONG_DOUBLE_TYPE_SIZE`, and `WCHAR_TYPE_SIZE`.
- Assembly-label helpers `LOCAL_LABEL_PREFIX` and `ASM_GENERATE_INTERNAL_LABEL`.

## Control Flow
The file contributes no executable code; its macros alter preprocessing, assembly, linking, and ABI defaults. Driver expansion chooses the FreeBSD dynamic linker spec, while target defaults set a 64-bit v9 ELF environment with stack bias, 128-bit long double by option, and GNU ld-friendly ctor/dtor behavior.

## Dependencies
It depends on generic FreeBSD target macros such as `FBSD_DYNAMIC_LINKER`, `FBSD_ENDFILE_SPEC`, and `FBSD_TARGET_CPU_CPP_BUILTINS`, plus the SPARC base target header contract.

## Integration Points
This header sits on top of the SPARC ELF configuration and tells the GCC driver and back end how FreeBSD should differ from Solaris, Linux, or embedded SPARC targets.

## Risks
Spec and ABI changes here affect all SPARC64 FreeBSD builds. Mismatches in dynamic linker paths, default code model, or `long double` size can break binary compatibility. The configuration also assumes GNU ld semantics for ctor/dtor sections.

## Test/Build Signals
Useful signals are preprocessor builtin tests for `__sparc64__`, driver tests for the FreeBSD dynamic linker and link flags, ABI tests for type sizes, and successful links against the FreeBSD startup/endfile set.
