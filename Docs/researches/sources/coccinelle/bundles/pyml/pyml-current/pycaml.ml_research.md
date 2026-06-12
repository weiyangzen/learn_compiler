# Research: sources/coccinelle/bundles/pyml/pyml-current/pycaml.ml

## Purpose

`pycaml.ml` is a compatibility facade that re-expresses pyml functionality in the older Pycaml API shape. Rather than reimplementing Python bindings, it maps Pycaml-style type tags, error enums, conversion helpers, callback wrappers, profiling hooks, and registration utilities onto the newer `Py` module implementation.

## Important APIs and Data Structures

- `pyobject_type` and `pyerror_type` are the main compatibility enums, classifying Python values and Python exception classes in Pycaml terms.
- `pytype_name`, `_py_type_of_pyobject_type`, and `pyobject_type_of_py_type` translate between compatibility tags and pyml's `Py.Type.t`.
- `exception Pycaml_exn of (pyerror_type * string)` is the compatibility-layer exception used for argument/type validation and list-shape checks before converting failures into Python exceptions.
- `unpythonizing_function` and `python_interfaced_function` are the core adapter combinators: they validate Python arguments against expected Pycaml-style types, optionally run extra guards, execute OCaml logic, and map raised OCaml exceptions into Python exceptions.
- Profiling state is maintained in `py_profiling_active` and a lazily created hash table keyed by callback name with `[| total_time; nr_calls |]` counters.
- Registration helpers such as `register_for_python` and `register_pre_functions_for_python` expose OCaml callbacks in a Python module named `ocaml`.

## Control Flow

1. The file begins by defining type taxonomies and conversion helpers between Pycaml and pyml representations.
2. It `include`s `Pywrappers.Pycaml`, then overrides or supplements many legacy names with implementations built on `Py`, `Py.Run`, `Py.Import`, `Py.Callable`, `Py.String`, `Py.List`, `Py.Tuple`, `Py.Long`, and `Py.Capsule`.
3. `unpythonizing_function` enforces arity and type expectations, handles special cases such as `EitherStringType` and `CamlpillSubtype`, optionally checks extra guards, and finally passes an OCaml array of validated arguments to the supplied body.
4. `python_interfaced_function` wraps that validator/executor in broad exception translation. Standard OCaml exceptions like `Not_found`, `Division_by_zero`, `Failure`, `Invalid_argument`, and `Out_of_memory` are converted to `Py.Err` exceptions with Pycaml-style messages; existing `Py.E` and `Py.Err` exceptions are preserved.
5. If profiling is active and a callback name is supplied, callback execution is timed with `Unix.gettimeofday` and accumulated in the profiling hash.
6. The remainder of the file provides data-conversion utilities for homogeneous lists and nested lists, registration helpers, array-to-Python helpers, capsule wrapping utilities, and aliases back into pyml primitives.

## Dependencies

- Directly depends on `Py`, `Pywrappers.Pycaml`, and the nested pyml modules those names expose.
- Uses `Stdcompat.Lazy`, `Hashtbl`, `Unix`, and `Printexc` for profiling and exception/reporting behavior.
- Assumes pyml's `Capsule` support for the legacy "ocaml pill" abstraction.

## Integration Points

- This file is the bridge for codebases that still expect Pycaml naming and behavior while using pyml underneath.
- Its callback-registration helpers integrate OCaml functions into a Python `ocaml` module, which mirrors long-standing Pycaml usage patterns.
- It reuses pyml's execution and import paths (`Py.Run`, `Py.Import`, `Py.Module`) rather than maintaining a separate Python embedding stack.

## Risks

- The compatibility layer intentionally preserves legacy semantics, including old type categories and exception text, which can diverge from pyml's native abstractions.
- `pywrap_value` / `pyunwrap_value` and pill wrappers are fundamentally unsafe across type boundaries if callers lie about the embedded type.
- The exception translation block is broad and stringly typed; compatibility with legacy expectations comes at the cost of potentially obscuring original OCaml exception structure.
- Profiling is global and mutable, so concurrent or re-entrant usage can mix measurements across unrelated callback sites.

## Test and Build Signals

- Public profiling hooks (`py_activate_profiling`, `py_deactivate_profiling`, `py_profile_report`, `py_profile_reset`) are direct signals for callback instrumentation behavior.
- List/tensor conversion helpers raise `Pycaml_exn` with detailed shape/type mismatch messages, which are useful negative-path assertions.
- Successful integration is signaled by Python-visible callbacks created through `python_interfaced_function` and `register_for_python`, plus round-tripping through pill wrappers.
