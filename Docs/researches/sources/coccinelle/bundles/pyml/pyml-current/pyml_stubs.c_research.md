# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_stubs.c

## Purpose
`pyml_stubs.c` is the main OCaml-to-Python C bridge for the bundled PyML copy. It dynamically loads Python symbols, wraps `PyObject *` values into OCaml custom blocks, unwraps OCaml values back into Python objects, implements callback/capsule interop, and provides a set of specialized wrappers for parts of the Python and NumPy C APIs that are awkward to express through generated bindings alone.

## Important APIs/Data Structures
- `library_t`, `open_library`, `find_symbol`, `close_library`: platform-specific dynamic loading abstraction using `dlopen`/`dlsym` on Unix and `LoadLibrary`/`GetProcAddress` on Windows.
- Global runtime state: `version_major`, `version_minor`, `library`, `ucs`, `tuple_empty`, `debug_build`, `trace_refs_build`.
- `struct custom_operations pyops`: defines OCaml custom value behavior for Python-backed objects, including finalization, comparison, hashing, serialization, and deserialization.
- `pyml_wrap` / `pyml_unwrap`: central conversion layer between `PyObject *` and OCaml values, with small integer tags for common singleton cases such as `None`, booleans, null, and the empty tuple.
- `struct pyml_closure` plus `pyml_wrap_closure`: stores an OCaml closure and a `PyMethodDef` so Python can call back into OCaml via `PyCFunction_NewEx`.
- Capsule helpers: `wrap_capsule`, `unwrap_capsule`, `camlwrap_capsule`, `pyml_wrap_value`, `pyml_unwrap_value`.
- Error helpers: `PyErr_Fetch_wrapper`, `PyErr_Restore_wrapper`, `pyml_check_symbol_available`.
- String and Unicode helpers: wide-string conversion, UCS2/UCS4 array conversion, `StringAndSize_wrapper(...)` macro wrappers.
- NumPy helpers: `pyml_get_pyarray_api`, `get_pyarray_type`, `pyarray_of_floatarray_wrapper`, `pyarray_move_floatarray_wrapper`.
- File helpers: `open_file`, `close_file`, `file_of_file_descr`, with fallback to `_Py_fopen`/`_Py_wfopen` when present.

## Control Flow
- Library initialization starts in `py_load_library`.
  It opens either an explicit Python shared library or the default process image, discovers `Py_GetVersion`, infers major/minor version, resolves required and optional Python symbols, detects UCS mode, includes additional generated symbol bindings through `pyml_dlsyms.inc`, initializes Python, probes debug/trace-ref behavior, creates the cached empty tuple, and registers the custom OCaml operations.
- Normal object movement flows through `pyml_wrap` and `pyml_unwrap`.
  `pyml_wrap` special-cases null and Python singletons, increments references when needed, and allocates an OCaml custom block for general objects. `pyml_unwrap` reverses that mapping.
- OCaml callback exposure flows through `pyml_wrap_closure`.
  It allocates a rooted `struct pyml_closure`, wraps it in a Python capsule, builds a Python callable via `PyCFunction_NewEx`, and routes calls back into OCaml through `pycall_callback` or `pycall_callback_with_keywords`.
- Python exception transport flows through `PyErr_Fetch_wrapper` and `PyErr_Restore_wrapper`.
  Fetch normalizes exception triples into OCaml values; restore re-increments non-null objects before handing ownership back to Python.
- Custom serialization uses Python `pickle`.
  `pyserialize` imports `pickle`, calls `dumps`, and writes bytes into the OCaml serializer; `pydeserialize` reads bytes, calls `pickle.loads`, and stores the recovered `PyObject *`.
- NumPy support treats OCaml float arrays as Python array storage.
  `pyarray_of_floatarray_wrapper` builds a NumPy array view over OCaml-managed data, and `pyarray_move_floatarray_wrapper` rewrites the array’s `data` pointer when needed.

## Dependencies
- OCaml runtime headers from `caml/*` for custom values, GC roots, callbacks, serialization, and exceptions.
- Python ABI symbols resolved at runtime rather than linked normally.
- Local declarations from `pyml_stubs.h`.
- Generated includes `pyml.h`, `pyml_dlsyms.inc`, and `pyml_wrappers.inc`.
- NumPy C API tables when NumPy-specific wrappers are used.
- C standard library, `dlfcn.h` on Unix, and Windows loader APIs on Windows.

## Integration Points
- Called by the higher-level OCaml `Py` bindings through exported `CAMLprim` wrappers.
- Shares singleton conventions with the OCaml side by encoding `null`, `None`, booleans, and empty tuple as tagged immediates.
- Supports `Py.Callable`, `Py.Capsule`, marshaling, traceback generation, file loading, and NumPy array exposure that are exercised by `pyml_tests.ml`.
- `py_finalize_library` tears down the dynamically opened library state but leaves correctness dependent on higher-level lifetime discipline.

## Risks
- The file mixes manual reference counting, OCaml GC roots, and dynamic symbol lookup; mistakes here can become leaks, use-after-free bugs, or crashes.
- `version_minor` is inferred from a single character in `Py_GetVersion`; multi-digit minors are not parsed robustly.
- Several wrappers hard-exit on unsupported argument counts or type mismatches instead of raising OCaml exceptions, which makes failures abrupt.
- NumPy array wrappers expose OCaml memory directly to Python and mutate raw `data` pointers, so lifetime and representation assumptions are fragile.
- File and Unicode handling diverges across Python versions and platforms; `_Py_fopen`/`_Py_wfopen` availability is version-specific.
- Finalization order is sensitive: `py_finalize_library` closes the shared library after decrementing `tuple_empty`, so stale wrappers after finalization are dangerous.

## Test/Build Signals
- `pyml_tests.ml` directly exercises behavior implemented here: callbacks, capsules, exception restore/fetch, file loading, iteration, NumPy interop, marshaling, debug-build checks, and frame creation related traceback paths.
- The dynamic loading strategy implies builds do not require direct link-time binding to one exact Python library, but runtime symbol presence is mandatory.
- The presence of generated includes indicates this file depends on a code-generation step elsewhere in the PyML bundle build.
