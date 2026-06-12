# Research: sources/coccinelle/bundles/pyml/pyml-current/numpy_stubs.c

## Purpose

`numpy_stubs.c` is the C bridge that makes zero-copy conversion possible between OCaml bigarrays and NumPy arrays in the pyml bundle. It exposes two OCaml-callable stub functions: one wraps an OCaml bigarray as a NumPy array view, and the other unwraps a NumPy array into an OCaml bigarray descriptor while preserving the Python object's lifetime.

## Important APIs and Data Structures

- `pyarray_of_bigarray_wrapper` converts an OCaml bigarray triple of `(numpy_api, ndarray subtype, bigarray)` into a Python `ndarray` using the NumPy C API entry table.
- `bigarray_of_pyarray_wrapper` inspects a `PyArrayObject_fields` instance and builds an OCaml bigarray view over the NumPy buffer.
- `struct numpy_custom_operations` extends OCaml custom operations with an extra `PyObject *obj` field so the backing NumPy object can be `Py_DECREF`'d when the OCaml bigarray is finalized.
- `numpy_finalize` is the custom finalizer that decrements the Python reference count and frees the dynamically allocated custom-ops wrapper.
- Helper hooks imported from elsewhere in pyml are central to integration: `pyml_wrap`, `pyml_unwrap`, `pyml_assert_initialized`, `pyml_get_pyarray_api`, and `pyobjectdescr`.

## Control Flow

1. `pyarray_of_bigarray_wrapper` asserts the Python runtime is initialized, unwraps the `_ARRAY_API` capsule, and extracts `PyArray_New` from slot 93 of NumPy's C API table.
2. It copies the OCaml bigarray dimensions into a temporary `npy_intp *dims` buffer, maps OCaml bigarray kinds to NumPy `NPY_*` dtypes, maps the layout flag to either `NPY_ARRAY_CARRAY` or `NPY_ARRAY_FARRAY`, and passes the existing OCaml data pointer to `PyArray_New`.
3. The resulting Python array borrows the OCaml buffer rather than copying it, and the stub returns it through `pyml_wrap(..., true)` so OCaml receives a managed `Py.Object.t`.
4. `bigarray_of_pyarray_wrapper` takes the reverse direction: it unwraps the Python object, reads rank, shape, dtype, flags, and data pointer directly from `PyArrayObject_fields`, then maps NumPy dtype/layout metadata back to OCaml `caml_ba_kind` and `caml_ba_layout`.
5. It allocates an OCaml bigarray descriptor with `caml_ba_alloc`, increments the Python array reference count, swaps the bigarray's default custom ops with a heap-allocated `numpy_custom_operations` record, and returns an OCaml triple of `(kind, layout_is_fortran, bigarray)`.

## Dependencies

- OCaml runtime headers: `caml/mlvalues.h`, `caml/memory.h`, `caml/fail.h`, `caml/alloc.h`, `caml/bigarray.h`, and `caml/custom.h`.
- pyml stub support from `pyml_stubs.h`, especially initialization checks and object wrapping/unwrapping helpers.
- NumPy C API layout and constants such as `PyArrayObject_fields`, `NPY_FLOAT`, `NPY_ARRAY_C_CONTIGUOUS`, and `NPY_ARRAY_FARRAY`.
- Python reference-counting semantics through `Py_INCREF` and `Py_DECREF`.

## Integration Points

- This file is the low-level implementation behind pyml's higher-level NumPy support exposed from OCaml. `py.ml` declares related externals for floatarray handling and documents the more general `Numpy` module in its interface.
- `numpy_tests.ml` exercises the same conversion path semantically by proving that mutations made from Python are visible from OCaml bigarrays and vice versa.
- The returned triple from `bigarray_of_pyarray_wrapper` is shaped for OCaml-side kind/layout validation rather than only raw buffer recovery, which implies a coordinating OCaml layer above this stub.

## Risks

- The NumPy API call dispatch uses a hard-coded slot index (`PyArray_API[93]`) for `PyArray_New`; this is version-coupled and brittle if the assumed API layout changes.
- Only a subset of OCaml bigarray kinds and only contiguous C/Fortran layouts are supported. Unsupported dtypes or non-contiguous NumPy arrays fail with `caml_failwith`.
- `NPY_INT` is mapped to `CAML_BA_INT32`, which assumes a specific NumPy integer-width contract rather than probing platform width dynamically.
- The OCaml bigarray custom-ops table is replaced per-instance with a heap allocation. If that machinery is misused elsewhere, lifetime bugs or leaks are possible.
- The wrapper exposes shared mutable storage across the OCaml and Python runtimes, so aliasing and concurrent access semantics are left to callers.

## Test and Build Signals

- The file is compiled as a C stub and therefore requires both OCaml bigarray headers and Python/NumPy headers to be available at build time.
- Runtime failure messages are explicit and form useful test or CI signals: `"Unsupported bigarray kind for NumPy array"`, `"Unsupported NumPy kind for bigarray"`, and the corresponding layout failures.
- The implementation assumes Python has already been initialized; misuse will trip `pyml_assert_initialized`.
- Behavioral validation is implied by `numpy_tests.ml`, especially the zero-copy mutation checks for 1D and 2D arrays and invalid kind/layout rejection.
