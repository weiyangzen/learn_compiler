# Research: sources/gcc/gcc/config/sparc/linux64.h

## Purpose
This header defines the 64-bit and bi-arch Linux/SPARC target policy, including dual linker specs, default CPU/code-model behavior, `-m32`/`-m64` option handling, native CPU detection, and ABI/security defaults.

## Important APIs/Data Structures
- Builtin hook `TARGET_OS_CPP_BUILTINS`.
- Bi-arch spec fragments `LINK_ARCH32_SPEC`, `LINK_ARCH64_SPEC`, `LINK_ARCH_SPEC`, `LINK_ARCH_DEFAULT_SPEC`, and `SUBTARGET_EXTRA_SPECS`.
- Driver policy macros `CC1_SPEC`, `OPTION_DEFAULT_SPECS`, `DRIVER_SELF_SPECS`, and `ASAN_CC1_SPEC`/`ASAN_REJECT_SPEC`.
- ABI/runtime settings including `TARGET_DEFAULT`, `SPARC_DEFAULT_CMODEL`, `SPARC_LONG_DOUBLE_TYPE_SIZE`, `TARGET_THREAD_SSP_OFFSET`, and `MULTILIB_DEFAULTS`.

## Control Flow
The header first sets OS builtins and, when appropriate, 64-bit defaults. In bi-arch mode it then composes separate 32-bit and 64-bit linker fragments, validates `-m32`/`-m64` combinations in `CC1_SPEC`, injects default CPUs and VIS settings based on selected mode, and restricts ASan to 32-bit configurations. Remaining macros guide assembler flags, common symbol output, stack probing, executable stack notes, and profiling.

## Dependencies
It depends on `SPARC_BI_ARCH`, GNU userland target helpers, glibc dynamic linker paths, and `driver-sparc.cc` for native CPU detection. The file also expects base SPARC option names like `-mstack-bias`, `-mptr64`, and VIS-related flags.

## Integration Points
This header is the main Linux SPARC64 overlay and the place where dual-ABI coordination happens. It feeds both the GCC driver and the back end, while language-specific SPARC files add front-end metadata independently.

## Risks
Because it orchestrates bi-arch behavior, mistakes can desynchronize default CPU, pointer-size, long-double, dynamic linker, and library selection. The ASan restrictions and mode-specific injected defaults are particularly sensitive because they only fire under certain option combinations.

## Test/Build Signals
Key signals include `-m32`/`-m64` driver tests, default-mode checks, dynamic linker path validation, ASan rejection tests for unsupported modes, and ABI regression tests for `wchar_t`, `long double`, and SSP offsets.
