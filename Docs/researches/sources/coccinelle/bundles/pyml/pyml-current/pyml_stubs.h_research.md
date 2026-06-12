# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_stubs.h

## Purpose
`pyml_stubs.h` is a reduced, self-contained declaration layer for the Python and NumPy ABI pieces needed by `pyml_stubs.c`. It avoids including full `Python.h` while still describing enough object layout, type flags, and function pointer types for dynamic binding and low-level inspection.

## Important APIs/Data Structures
- `PyObjectDescr`, `PyVarObject`, `PyTypeObject`: simplified object layout declarations used to inspect reference counts, type pointers, type flags, and deallocation callbacks.
- `pyobjectdescr(PyObject *obj)`: helper declared here and implemented in `pyml_stubs.c` to account for debug-trace Python builds with extra header fields.
- Assertion helpers: `pyml_assert_initialized`, `pyml_assert_python2`, `pyml_assert_python3`, `pyml_assert_ucs2`, `pyml_assert_ucs4`.
- NumPy declarations:
  `enum NPY_TYPES`, `PyArray_Descr`, `PyArray_ArrayDescr`, `PyArrayObject_fields`, `pyml_get_pyarray_api`.
- Scalar and pointer typedefs:
  `Py_ssize_t`, `Py_intptr_t`, `npy_intp`, `PyCompilerFlags`, `PyMethodDef`, `PyCFunction`, `PyCapsule_Destructor`.
- Reference-count macros:
  `Py_INCREF`, `Py_XINCREF`, `Py_DECREF`.
- Type and comparison constants:
  `Py_TPFLAGS_*`, `Py_LT` through `Py_GE`, and NumPy array flag macros.

## Control Flow
- This file does not execute logic itself; its control role is structural.
- `pyml_stubs.c` includes it first, then uses these declarations to:
  inspect object headers,
  call `tp_dealloc` through `Py_DECREF`,
  classify Python objects by `tp_flags`,
  interpret NumPy array headers,
  and construct `PyMethodDef` values for OCaml closures exported as Python callables.

## Dependencies
- Standard C headers such as `stdbool.h`, `stdint.h`, `stddef.h`, and `stdio.h`.
- Platform-specific definition of `ssize_t`, including a Visual Studio fallback through `BaseTsd.h`.
- The declarations are intentionally copied from Python and NumPy headers rather than imported directly, so they depend on ABI compatibility assumptions staying valid.

## Integration Points
- `pyml_stubs.c` relies on this header to stay independent of Python development headers at compile time.
- The OCaml runtime never sees these declarations directly, but every wrapped `PyObject *` operation depends on them being layout-correct.
- NumPy-related wrappers in `pyml_stubs.c` use the array declarations and flags defined here.

## Risks
- Because these declarations are simplified copies, upstream Python or NumPy layout drift can silently invalidate them.
- The custom `Py_DECREF` macro invokes the type’s `tp_dealloc` manually, so any mismatch in the local `PyTypeObject` model is high risk.
- The header assumes enough commonality across Python 2, Python 3, debug builds, and Windows/Unix builds to support one C bridge; edge-version differences can break that assumption.

## Test/Build Signals
- The file has no standalone tests, but failures here would surface broadly through `pyml_tests.ml`, especially type classification, refcount-sensitive code, callbacks, and NumPy integration.
- Its design signals that the bundle is built against a lightweight local ABI shim instead of requiring full Python headers during compilation.
