# Research: sources/gcc/gcc/config/sol2.h

## Purpose
This header defines the generic Solaris 2 target policy for GCC: fundamental type mappings, preprocessor builtins, multilib defaults, assembler/linker/startfile specs, sanitizer/CTF support, Solaris-specific attributes and pragmas, and hook bindings into shared Solaris helper code.

## Important APIs/Data Structures
- Type and ABI macros such as `WCHAR_TYPE`, `WINT_TYPE`, `PID_TYPE`, `INTPTR_TYPE`, and the `INT*_TYPE`/`UINT*_TYPE` families.
- Driver and tool spec macros including `TARGET_OS_CPP_BUILTINS`, `ASM_SPEC_BASE`, `STARTFILE_SPEC`, `ENDFILE_SPEC`, `LINK_SPEC`, `LIBASAN_EARLY_SPEC`, `LINK_ARCH_SPEC`, and `SUBTARGET_EXTRA_SPECS`.
- Solaris-specific feature bindings: `TARGET_FORMAT_TYPES`, `SUBTARGET_INSERT_ATTRIBUTES`, `SUBTARGET_ATTRIBUTE_TABLE`, `TARGET_CXX_DECL_MANGLING_CONTEXT`, and `TARGET_ASM_ASSEMBLE_VISIBILITY`.
- Exported GC-visible state `solaris_pending_aligns`, `solaris_pending_inits`, and `solaris_pending_finis`.

## Control Flow
The header composes Solaris behavior mainly through spec strings and target macros. During preprocessing it defines UNIX/SVR4/Solaris-related builtins and C++ library compatibility macros; during driver expansion it chooses start files, linker emulation, sanitizer wiring, VTV objects, and Solaris ld versus GNU ld variants; and during assembly/output it routes attribute insertion, visibility directives, and `.init`/`.fini` emission to helper functions in `sol2.cc`.

## Dependencies
It depends on generic GCC target infrastructure, target-specific `ARCH32_EMULATION` and related values supplied by CPU subtargets, and helper symbols declared in `sol2-protos.h`. It also assumes availability of Solaris toolchain capabilities such as Sun ld options, optional CTF support, and `nm -png`.

## Integration Points
This is the common Solaris layer inherited by multiple architecture backends, notably SPARC Solaris. It bridges front-end pragma support, back-end assembly quirks, and driver/linker behavior so that CPU-specific Solaris headers can override only the pieces they need.

## Risks
The header is specification-heavy and packed with conditionals for linker flavor, multilib mode, sanitizers, VTV, and CTF. Small edits can change user-visible driver behavior across all Solaris targets. Because much of the logic is string-based, errors are often caught only in integration tests or real links.

## Test/Build Signals
Important signals include target macro tests, startfile/endfile selection checks, linker command validation under Sun ld and GNU ld, sanitizer/PIE/CTF option tests, and Solaris-specific attribute or pragma regression tests. Successful cross-target builds also confirm the macro contract remains consistent for architecture overlays.
