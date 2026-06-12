# Research: sources/coccinelle/bundles/pyml/pyml-current/numpy.ml

## Purpose
Implements the OCaml-side bridge between PyML and NumPy arrays using shared storage with OCaml bigarrays.

## Important APIs/Data Structures
- Native bindings `pyarray_of_bigarray` and `bigarray_of_pyarray`.
- Cached subtype machinery via `pyarray_subtype_ref` and `pyarray_subtype`.
- Conversion functions `of_bigarray`, `to_bigarray`, and polymorphic `to_bigarray_k`.
- Introspection helpers `compare_kind`, `compare_layout`, and `check_kind_and_layout`.

## Control Flow
`of_bigarray` wraps an OCaml bigarray as a NumPy array and stores a capsule to keep the underlying value alive. `to_bigarray` and `to_bigarray_k` validate that a Python object is a NumPy array, recover kind/layout/array information via a stub, and either check expected types or pass the existential package to a polymorphic callback.

## Dependencies
Depends on `Py`, `Bigarray`, and native C stubs named `*_wrapper`. It also uses PyML lifecycle hooks such as `Py.on_finalize`.

## Integration Points
This file is the runtime-facing NumPy bridge for PyML, complementing the separate `numpy.mli` API and the upstream Makefile targets that build `numpy.cma/cmxa/cmxs`.

## Risks
Type-safety partly relies on runtime checks and selective `Obj.magic`, so incorrect stub behavior or unsupported kinds/layouts can produce invalid results. Lifetime management between Python and OCaml heaps is subtle and handled through capsules and finalization hooks.

## Test/Build Signals
Compilation and linkage of the NumPy stubs are required. The upstream `numpy_tests` targets referenced in the Makefile are the natural validation path for these conversions.
