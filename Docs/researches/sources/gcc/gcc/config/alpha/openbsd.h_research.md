# Research: sources/gcc/gcc/config/alpha/openbsd.h

## Purpose
This file configures GCC for Alpha OpenBSD. It establishes stricter default floating-point flags, OpenBSD-specific link and crt specs, OS builtins, LP64 data model types, and local label formatting.

## Important APIs/Data Structures
- `TARGET_DEFAULT` enables `MASK_FPREGS`, `MASK_IEEE`, and `MASK_IEEE_CONFORMANT` by default.
- `LINK_SPEC`, `STARTFILE_SPEC`, and `ENDFILE_SPEC` encode OpenBSD runtime loader, PIE/static startup objects, and crtbegin/crtend policy.
- `TARGET_OS_CPP_BUILTINS()` delegates to OpenBSD ELF and LP64 builtin helpers.
- Type overrides for `SIZE_TYPE`, `PTRDIFF_TYPE`, `INTMAX_TYPE`, `UINTMAX_TYPE`, `WCHAR_TYPE`, `WINT_TYPE`, and related sizes pin the source-language ABI.

## Control Flow
- Preprocessing injects OpenBSD-wide macros through shared helper macros.
- Driver spec expansion selects startup objects based on `shared`, `pg`, `p`, `static`, and `nopie` combinations, including `rcrt0` for PIE-capable non-shared cases.
- Type macro overrides are consumed throughout the front end and middle end when laying out language-visible types.

## Dependencies
- Depends on OpenBSD common macros such as `OPENBSD_OS_CPP_BUILTINS_ELF()` and `OPENBSD_OS_CPP_BUILTINS_LP64()`.
- Inherits general Alpha ABI behavior from `alpha.h`.

## Integration Points
- Connects the Alpha code generator to OpenBSD’s loader path `/usr/libexec/ld.so`, crt object set, and LP64 ABI expectations.
- The local label prefix setting affects assembly emission compatibility with the system assembler and tools.

## Risks
- Startup-file selection is dense and sensitive to PIE/static option combinations.
- The stronger default IEEE flags change generated code semantics relative to other Alpha ports; regressions would appear as ABI or FP behavior changes rather than compile errors.
- Data-model overrides must stay synchronized with OpenBSD system headers.

## Test/Build Signals
- Good target signals include OpenBSD Alpha link tests covering `-shared`, `-static`, `-nopie`, and profile startup objects.
- ABI-facing type overrides should be indirectly validated by libc/header compatibility and target ABI test coverage.
