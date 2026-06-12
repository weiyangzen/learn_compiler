# Research: sources/gcc/gcc/config/rs6000/altivec.h

## Purpose
This header is GCC's public AltiVec/VMX API for PowerPC. It exposes vector keywords when needed, maps standard AltiVec names onto GCC builtins, and provides predicate helpers and compatibility aliases spanning classic AltiVec through VSX, POWER8, POWER9, and POWER10 additions.

## Important APIs/Data Structures
- Compile guards require both `__VEC__` and `__ALTIVEC__`; otherwise inclusion fails with a diagnostic.
- Keyword compatibility macros optionally define `vector`, `pixel`, and `bool` for C or non-strict C++ environments.
- `#include "rs6000-vecdefines.h"` brings in the main vector builtin name set.
- Deprecated aliases map legacy `vec_*` spellings like `vec_lvx`, `vec_vand`, and `vec_vmaddfp` onto current builtin-backed names.
- Additional aliases expose VSX and newer ISA operations such as `vec_vsx_ld`, `vec_vclz`, `vec_vctz`, and `__builtin_vsx_xxpermx`.
- Predicate helpers are implemented as C++ templates or C macros for operations like `vec_all_eq`, `vec_any_gt`, `vec_all_nan`, and related comparisons.
- Miscellaneous helpers include `vec_dss`, `vec_splat_u8/u16/u32`, and `vec_step`.

## Control Flow
The file's main branching is compile-time. It first enforces ISA availability, then chooses whether to inject keyword macros, then chooses C++ template definitions versus C macros for predicate helpers. Additional branches refine predicate implementations for `__VSX__` and `__POWER9_VECTOR__`, allowing the same public API to bind to newer backend builtins when available.

## Dependencies
- GCC predefined macros such as `__VEC__`, `__ALTIVEC__`, `__VSX__`, and `__POWER9_VECTOR__`.
- Backend builtin support exported through `rs6000-vecdefines.h` and builtin names like `__builtin_vec_cmpge_p`.
- The RS/6000 backend's lowering of vector builtins into target instructions.

## Integration Points
This is a user-facing installed header. It bridges source compatibility between AltiVec code, Apple-flavored usage, and GCC backend builtins. Higher-level headers and user programs include it directly or indirectly to get vector type names and intrinsic entry points.

## Risks
- Macro aliasing of common words like `vector` and `bool` can interact badly with strict C++ or third-party code if the guard logic is changed.
- The header intentionally preserves deprecated spellings, which increases compatibility but broadens the surface that must stay semantically stable.
- Predicate helpers rely on backend builtin overloading behavior; backend changes can alter user-visible type checking or codegen.

## Test/Build Signals
Signals include successful inclusion only when `-maltivec` is active, correct availability of legacy and modern `vec_*` names, stable template/macro behavior in C and C++, and expected lowering of predicates and VSX aliases in rs6000 intrinsic tests.
