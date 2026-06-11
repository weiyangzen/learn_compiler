# Research: sources/bpftrace/src/stdlib/include/float.h

Source group: `group-004695-09672524c311`
Grouped report: `Docs/researches/groups/group-004695-09672524c311_research.md`

## `sources/bpftrace/src/stdlib/include/float.h`
Purpose: libc/compiler-facing floating-point characteristics header modeled after Clang’s resource headers. Important symbols/configuration: conditionally `#include_next <float.h>` on hosted Apple/MinGW/MSVC environments, then undefines and redefines `FLT_*`, `DBL_*`, `LDBL_*`, `DECIMAL_DIG`, C11 true-min/decimal-dig macros, and optional IEC 60559 `_Float16` macros from compiler builtins like `__FLT_MAX__` and `__builtin_flt_rounds()`. Integration role: normalizes floating-point constants to compiler intrinsic values while still allowing platform hosted headers to contribute extra platform-specific definitions first. Risks/study notes: behavior depends heavily on preprocessor environment (`__STDC_HOSTED__`, `__STRICT_ANSI__`, C version macros, `__STDC_WANT_IEC_60559_TYPES_EXT__`); include-next and mass `#undef` logic is portability-sensitive.
