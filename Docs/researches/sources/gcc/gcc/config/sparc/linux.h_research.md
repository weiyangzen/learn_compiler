# Research: sources/gcc/gcc/config/sparc/linux.h

## Purpose
This header defines the 32-bit Linux/SPARC ELF target policy, covering builtins, driver specs, assembler and linker options, ABI types, stack-checking, profiling, and native CPU detection hookup.

## Important APIs/Data Structures
- OS macro hook `TARGET_OS_CPP_BUILTINS`.
- Driver-side native CPU wiring via `EXTRA_SPEC_FUNCTIONS` and `DRIVER_SELF_SPECS`.
- Spec overrides `CC1_SPEC`, `LINK_SPEC`, `ASM_SPEC`, `ENDFILE_SPEC`, and `CPP_SUBTARGET_SPEC`.
- ABI and runtime macros such as `SIZE_TYPE`, `PTRDIFF_TYPE`, `WCHAR_TYPE`, `SPARC_LONG_DOUBLE_TYPE_SIZE`, `TARGET_THREAD_SSP_OFFSET`, and `NO_PROFILE_COUNTERS`.

## Control Flow
At preprocessing time the header defines Linux/GNU and optional `__LONG_DOUBLE_128__` builtins. During driver expansion it can rewrite `-mcpu=native`/`-mtune=native`, adds unwind tables for ASan, selects the ELF32 linker emulation and glibc dynamic linker, and passes PIC/relaxation flags to the assembler. Backend/runtime macros then steer type layout, stack probing, executable stack marking, and profiling convention.

## Dependencies
It depends on GNU userland target helpers, SPARC base hooks, glibc conventions, and `driver-sparc.cc` when native CPU detection is available.

## Integration Points
This is the 32-bit Linux OS overlay for SPARC. `linux64.h` generalizes similar policy to bi-arch or 64-bit defaults, while `sparc-c.cc` and `sparc-d.cc` add language-specific front-end metadata on top.

## Risks
The file mixes ABI policy, driver specs, and security/runtime knobs. A wrong dynamic linker, PIC flag, or SSP offset changes user-visible binaries immediately. Native CPU detection is host-dependent and can silently stop specializing code.

## Test/Build Signals
Strong signals include driver `-###` tests, Linux predefined macro tests, ABI size checks, ASan option tests, and link/runtime tests for glibc startup, stack checking, and executable-stack notes.
