# Research: sources/gcc/gcc/d/runtime.cc

## Purpose
`runtime.cc` models D runtime entry points inside the frontend and provides helpers for building calls to them from generated GCC trees. It is the narrow declaration/cache layer between frontend lowering code and druntime/libsupc++ functions such as assertions, bounds checks, exception helpers, allocation helpers, and invariant hooks.

## Important APIs/data structures
- `enum d_libcall_type`: frontend type vocabulary for runtime signatures, including primitive scalars, D arrays/strings, `Object`, `TypeInfo`, and pointers/const-qualified variants.
- `libcall_types[LCT_END]`: lazily populated cache from `d_libcall_type` to frontend `Type*`.
- `libcall_decls[LIBCALL_LAST]`: lazily created cache of GCC `FUNCTION_DECL`s for each runtime helper.
- `get_libcall_type(d_libcall_type type)`: converts enum categories to frontend `Type*`, reusing cached `Type::` singletons and DMD constructors like `arrayOf`, `pointerTo`, `immutableOf`, and `constOf`.
- `build_libcall_decl`: constructs the GCC `FUNCTION_DECL`, parameter list, varargs status, visibility, and call flags.
- `get_libcall(libcall_fn libcall)`: dispatches through `runtime.def` to instantiate a declaration on demand.
- `build_libcall_1`, `build_libcall(libcall_fn,int,...)`, and `build_libcall(libcall_fn,Type*,int,...)`: user-facing builders for call expressions, with the typed overload performing an explicit result conversion.

## Control flow
The core flow is demand-driven. Lowering code elsewhere asks `build_libcall(...)` for a given `libcall_fn`. That delegates to `build_libcall_1`, which first obtains the `FUNCTION_DECL` via `get_libcall`. If the declaration has not been built before, `get_libcall` enters the `switch` generated from `runtime.def`, calling `build_libcall_decl` with the runtime name, return-type enum, parameter-type enums, and expression flags.

`build_libcall_decl` resolves each `d_libcall_type` through `get_libcall_type`, treating `void` as the varargs terminator when seen in parameter positions. It then builds either a fixed-arity or varargs GCC function type, creates a public external artificial `FUNCTION_DECL`, and records attributes such as `ECF_NORETURN` or `ECF_MALLOC` through `set_call_expr_flags`.

After declaration lookup, `build_libcall_1` just collects the already-built tree arguments and emits a `CALL_EXPR`. The typed overload wraps the result in a conversion to the caller's requested D type when the runtime declaration is more generic than the use site.

## Dependencies
- D frontend type singletons and constructors from `dmd/aggregate.h` and `dmd/mtype.h`.
- GCC tree/folding utilities from `tree.h` and `fold-const.h`.
- D backend type conversion helpers from `d-tree.h`, especially `build_ctype` and `get_object_type`.
- Declarative runtime inventory in `runtime.def`.

## Integration points
- Consumed widely by lowering code in statement/expression generation, bounds checks, assertions, and exception handling.
- Couples to `typeinfo.cc` and `types.cc` through `Type::dtypeinfo`, `Type::typeinfoclass`, and `get_object_type`.
- Couples to druntime symbol names and C/C++ ABI names in `runtime.def`, including `__gdc_begin_catch` and `__cxa_*` functions.

## Risks
- Signature drift between `runtime.def` and actual runtime implementations can produce wrong-code or ABI mismatches without immediate compile failures.
- `get_libcall_type` assumes certain frontend singleton types are already initialized, especially `TypeInfo`, `ClassInfo`, and `Object`.
- The typed `build_libcall` overload trusts the caller's requested result type and can mask declaration/result mismatches via conversion.
- Some enum cases encode D-specific array/class abstractions; if those low-level layouts change elsewhere, runtime declarations here also need updates.

## Test/build signals
- Any generated code that emits assertions, array bounds checks, exceptions, class invariants, or GC allocation will exercise this layer.
- Regressions usually show up as unresolved symbols at link time, runtime ABI crashes, or malformed GCC trees in downstream passes.
- A useful verification surface is the D testsuite coverage for bounds-checking, throwing/catching, class invariants, and runtime-assisted array operations.
