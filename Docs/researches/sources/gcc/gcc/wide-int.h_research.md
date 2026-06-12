# Research: sources/gcc/gcc/wide-int.h

## Purpose

`wide-int.h` defines GCC's core finite-precision integer abstraction. It provides the public type system, storage model, traits, and most inline arithmetic/comparison operations for `wide_int`, `offset_int`, and `widest_int`, which GCC uses instead of raw host integers when it needs target-width-aware math.

## Important APIs/Data Structures

- `wide_int`, `offset_int`, `widest_int`, and `widest2_int` are the main exposed integer flavors.
- `generic_wide_int<storage>` is the common typed wrapper that supplies conversions, element accessors, operators, and debug dumping.
- `wide_int_storage` implements variable-precision storage with inline words up to `WIDE_INT_MAX_INL_PRECISION` and heap storage above that threshold.
- `fixed_wide_int_storage<N>` and `widest_int_storage<N>` back compile-time-fixed precision integers.
- `wide_int_ref_storage` and `wide_int_ref` provide non-owning decomposed views over other integer-like values.
- `wi::int_traits<T>` and `wi::binary_traits<T1, T2>` drive decomposition, precision classification, and result-type selection.
- Precision and sizing macros such as `WIDE_INT_MAX_INL_ELTS`, `WIDE_INT_MAX_PRECISION`, `WIDEST_INT_MAX_PRECISION`, `ADDR_MAX_PRECISION`, and `WIDE_INT_MAX_HWIS(PRECISION)` define representational limits.
- Arithmetic and predicate entry points live in namespace `wi`, including `add`, `sub`, `mul`, `div_trunc`, `div_floor`, `mod_*`, `lshift`, `lrshift`, `arshift`, `lrotate`, `rrotate`, `eq_p`, `lts_p`, `geu_p`, `mask`, and `shifted_mask`.
- `wi::overflow_type` and `wi::precision_type` capture overflow reporting and the compile-time precision model.

## Control Flow

- Most operations start by using `WI_*` helper macros plus `wi::int_traits` to choose a result object and expose writable word storage.
- Operands are normalized through `WIDE_INT_REF_FOR(T)` wrappers so the implementation can reason over a uniform `(val, len, precision)` view.
- `wi::binary_traits` determines whether the result should be a variable-precision `wide_int`, a fixed-precision type, or a `widest_int`.
- Arithmetic functions then branch between small fast paths and multiword helper routines. For example, `wi::add` and `wi::sub` special-case single-word or compile-time-fixed precisions before falling back to helpers like `add_large` and `sub_large`.
- Shift operations similarly test for out-of-range shifts, then use fast single-word handling where possible, otherwise call `lshift_large`, `lrshift_large`, or `arshift_large`.
- `wide_int_storage` itself controls lifetime flow: constructors and assignment detect whether the requested precision fits in the inline union buffer or requires heap allocation, and the destructor frees only heap-backed instances.

## Dependencies

- Relies on GCC-wide integer infrastructure such as `HOST_WIDE_INT`, `signop`, `gcc_assert`, `STATIC_ASSERT`, `XNEWVEC`, `XDELETEVEC`, and `GTY`.
- Assumes surrounding GCC headers supply target constants like `MAX_BITSIZE_MODE_ANY_INT` and `HOST_BITS_PER_WIDE_INT`.
- Integrates with GMP-facing code through declarations like `wi::to_mpz`.
- References tree and RTL conversion entry points in the interface contract, including `wi::to_wide`, `wi::to_offset`, `wi::to_widest`, and `rtx_mode_t`.

## Integration Points

- This header is foundational for tree, GIMPLE, and RTL code that needs target-precision arithmetic without truncating to host widths.
- `offset_int` is explicitly positioned as the address-arithmetic representation, replacing older `HOST_WIDE_INT` address code in parts of GCC.
- `widest_int` supports passes that need cross-type arithmetic, especially induction-variable analysis and mixed-precision reasoning.
- The storage/traits design allows trees, RTL values, constants, and primitive host integers to participate in a shared arithmetic API without eagerly copying everything into owned storage.

## Risks

- Semantics depend on precision discipline. The file explicitly assumes callers match operand and result precisions correctly for the default `wide_int` flavor.
- Signedness is not intrinsic to `wide_int`; callers must pass `signop` for comparisons, division, shifts, and overflow-sensitive operations.
- `offset_int` and `widest_int` have intentionally surprising behavior around shifts/rotates and around larger-precision arithmetic differing from narrow hardware-width math.
- Variable-precision `wide_int_storage` can allocate on the heap for large precisions, so code that assumes trivially cheap value movement can regress unexpectedly.
- Host-dependent-precision sources are deliberately blocked from becoming owning `wide_int` objects, which is important for portability but easy to trip when adding new traits specializations.

## Test/Build Signals

- The file is heavily inline/template-based, so ordinary GCC compilation is a strong build signal: many users instantiate these operations across the compiler.
- There are multiple compile-time guards such as `STATIC_ASSERT` checks on precision relationships and result-type compatibility.
- No selftests live in this header, so behavioral validation depends on the wider GCC test matrix and on components that instantiate `wi::*` operations in real passes.
