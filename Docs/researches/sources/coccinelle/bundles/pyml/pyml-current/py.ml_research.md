# Research: sources/coccinelle/bundles/pyml/pyml-current/py.ml

## Purpose

`py.ml` is the main implementation of pyml's OCaml-facing Python binding layer. It owns interpreter discovery and initialization, wraps large portions of the Python C API into structured OCaml modules, translates Python exceptions into OCaml exceptions and back, and provides convenience layers for modules, calls, iteration, marshaling, execution, NumPy-backed arrays, and GIL management.

## Important APIs and Data Structures

- Global runtime state is tracked through mutable refs such as `initialized`, `version_value`, `version_major_value`, `version_minor_value`, `program_name`, `python_home`, `pythonpaths`, `library_filename`, and `on_finalize_list`.
- Interpreter loading relies on low-level externals like `load_library`, `finalize_library`, `is_debug_build`, `pywrap_closure`, `pyerr_fetch_internal`, `pyerr_restore_internal`, `pycapsule_isvalid`, `pycapsule_check`, and `pyframe_new`.
- Exception transport is built around `exception E of pyobject * pyobject`, the `fetched_exception` cache, and lazy refs `ocaml_exception_class` / `ocaml_exception_capsule`.
- The file defines most public functionality through nested modules including `Object`, `Type`, `Capsule`, `Err`, `Callable`, `Import`, `Module`, `Iter`, `Sequence`, `Tuple`, `Dict`, `List`, `Marshal`, `Array`, `Run`, and `Gil`.
- NumPy integration for OCaml `floatarray` lives in `module Array`, with cached `numpy_info`, an OCaml capsule used to tie Python arrays back to their source floatarray, and externals such as `get_pyarray_type`, `pyarray_of_floatarray`, and `pyarray_move_floatarray`.

## Control Flow

1. Startup begins with version parsing and library-discovery helpers. The file can query `python --version`, locate a matching interpreter, inspect shared-library dependencies via `ldd` or `otool -L`, consult `pkg-config`, `ldconfig`, `PYTHONHOME`, and `PYTHONPATH`, then choose and load a Python library.
2. `initialize` is the central runtime entry point. It rejects double initialization, resolves interpreter/library configuration, temporarily amends environment variables if needed, optionally preserves the process `SIGINT` behavior via `keep_sigint`, loads the library, records the Python version, and flips `initialized := true`.
3. `finalize` runs registered finalizers, performs a major GC, unloads the library, undoes temporary environment changes, and resets initialization state.
4. Any wrapper that receives Python API results passes through helpers such as `check_not_null`, `check_some`, `check_error`, `check_int`, or `assert_int_success`. A null/error return triggers `python_exception`, which either re-raises a stored OCaml exception from a capsule or raises `E (ptype, pvalue)` after caching the fetched Python exception tuple.
5. The nested modules provide typed facades over raw wrappers. `Object` handles attribute and item access, calls, hashing, coercions, and truthiness. `Err` manages Python exception state. `Callable`, `Module`, `Import`, `Run`, and `Gil` provide higher-level execution and embedding utilities.
6. `Array.numpy` builds a Python NumPy object sharing an OCaml `floatarray` buffer, stores a capsule attribute linking back to the OCaml array, and registers a GC alarm to keep NumPy's view synchronized if the OCaml floatarray moves.
7. The file ends with compatibility helpers such as `set_argv`, `last_value`, and a legacy `compile` wrapper that maps polymorphic variants onto pyml's `input` and optimization enums.

## Dependencies

- Extensive dependency on pyml's generated/raw wrapper layer through `Pywrappers`, plus type helpers from `Pytypes`, utility functions from `Pyutils`, and compatibility helpers from `Stdcompat`.
- System integration uses `Unix`, `Gc`, `Weak`, `Lazy`, and `Printexc`.
- Platform-specific behavior is delegated to `Pyml_arch`, especially for dynamic library inspection commands and file-descriptor conversion.
- NumPy-related functionality depends on Python-side `numpy.core.multiarray` and the `_ARRAY_API` capsule being importable at runtime.

## Integration Points

- `py.ml` is the implementation behind the public interface in `py.mli`, so most other pyml OCaml modules consume it as the core runtime surface.
- `pycaml.ml` adapts this implementation into the older Pycaml-style API, reusing `Py`, `Py.Err`, `Py.Capsule`, `Py.Callable`, `Py.Run`, and related modules directly.
- The C stubs for NumPy and general Python bindings are reached through the many `external` declarations at the top of the file and inside specialized submodules.
- The `Run`, `Import`, and `Module` modules make this file the central integration point for embedding Python code execution inside OCaml applications.

## Risks

- The file centralizes substantial mutable global state. Initialization order mistakes, double initialization, or finalize-after-use bugs can surface far away from call sites.
- Dynamic interpreter/library discovery is platform- and environment-sensitive. It shells out to system commands and parses their output, which is inherently brittle.
- Exception bridging is subtle: it mixes Python exceptions, cached fetched exceptions, and OCaml exceptions re-encoded in capsules. Any mismatch in that protocol can produce confusing cross-language failure modes.
- The floatarray-to-NumPy bridge depends on OCaml floatarray representation details and a GC alarm to handle movement. That is efficient but delicate.
- A very large API surface is implemented in one file, so changes can unintentionally affect unrelated modules through shared helpers and version gates.

## Test and Build Signals

- Initialization emits explicit failures for common misconfiguration states, including already-initialized runtime, version mismatches, command lookup failures, and missing Python libraries.
- Public helpers like `Err.set_interrupt_ex` guard behavior on Python version, which is a useful runtime signal for version-sensitive tests.
- The presence of `Array.numpy`, `Run.ipython`, and broad wrapper modules implies integration testing should cover embedding, execution, exception propagation, and shared-buffer behavior, not only pure type conversions.
- The file registers `exception_printer` with `Printexc`, so human-readable `Py.E` formatting is an observable diagnostic signal during tests and debugging.
