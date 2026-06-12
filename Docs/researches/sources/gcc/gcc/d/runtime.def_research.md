# Research: sources/gcc/gcc/d/runtime.def

## Purpose
`runtime.def` is the declarative table of D runtime helper functions that generated code may call. It centralizes the symbolic `libcall_fn` mapping data: helper name, return type, parameter types, and GCC expression-call flags.

## Important APIs/data structures
- `DEF_D_RUNTIME(CODE, NAME, FLAGS...)`: master macro consumed by `runtime.cc`.
- Parameter-builder macros `P0` through `P5`: encode arity and `d_libcall_type` parameters in a compact macro form.
- `RT(T1)`: helper for return type encoding.
- Entries cover:
  - assertion/unittest failures (`_d_assertp`, `_d_assert_msg`, `_d_unittestp`, `_d_unittest_msg`);
  - array-bounds traps (`_d_arrayboundsp`, `_d_arraybounds_slicep`, `_d_arraybounds_indexp`);
  - finalizer hooks (`_d_callfinalizer`, `_d_callinterfacefinalizer`);
  - GC allocation (`_d_allocmemory`);
  - UTF append helpers (`_d_arrayappendcd`, `_d_arrayappendwd`);
  - exception helpers (`_d_throw`, `__gdc_begin_catch`, `__cxa_begin_catch`, `__cxa_end_catch`);
  - invariant checking (`_D2rt10invariant_12_d_invariantFC6ObjectZv`).

## Control flow
This file is data-only and participates in control flow through macro expansion. `runtime.cc` defines `DEF_D_RUNTIME` to build a `switch` over `libcall_fn`; each row maps a `LIBCALL_*` enumerator to a call to `build_libcall_decl(NAME, TYPE, FLAGS, PARAMS)`.

The encoded flags influence downstream control flow in GCC optimization and diagnostics. For example, `ECF_NORETURN` changes CFG expectations, and `ECF_MALLOC` informs aliasing/optimization around allocation results.

## Dependencies
- Consumed by `sources/gcc/gcc/d/runtime.cc`.
- Relies on `d_libcall_type` enum constants such as `LCT_OBJECT`, `LCT_ARRAYPTR_BYTE`, and `LCT_NORETURN` being defined by the includer.
- Depends on druntime and C++ runtime symbol names staying stable.

## Integration points
- Bridges D frontend lowering to druntime and libsupc++ ABI entry points.
- Its parameter encodings must remain consistent with D data-layout decisions in `types.cc` and RTTI/class layout in `typeinfo.cc`.
- `__gdc_begin_catch` and `__cxa_*` entries connect D exception lowering to GCC/C++ EH runtime behavior.

## Risks
- The file hardcodes mangled or ABI-specific names. Any runtime refactor requires synchronized updates here.
- Mis-specified `ECF_*` flags can create optimizer miscompilations, especially for `noreturn` and allocation semantics.
- The compact macro encoding is easy to edit incorrectly, especially around pointer-to-array versus array-by-value distinctions.

## Test/build signals
- Link-time symbol resolution for D binaries is the fastest signal that names are still correct.
- Runtime behavior around exceptions, assertions, bounds checks, and invariants validates signature correctness.
- Since the file is included into a `switch`, syntax mistakes or enum drift will usually surface as compile errors in `runtime.cc`.
