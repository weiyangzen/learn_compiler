# Research: sources/coccinelle/bundles/pyml/pyml-current/pycaml.mli

## Purpose

`pycaml.mli` is the public compatibility interface for the Pycaml-style layer built on top of pyml. It preserves the older naming scheme and callback/data-conversion abstractions so existing embedders can keep using Pycaml conventions while linking against pyml's implementation.

## Important APIs and Data Structures

- Compatibility-facing core types are declared near the top: `pyobject`, opaque callback registration types `funcptr` and `funcent`, `pymodule_func`, `pyobject_type`, and `pyerror_type`.
- Runtime services exposed by the interface include profiling hooks, initialization/finalization, `pytype`, list/array conversion helpers, callback wrappers, string conversion helpers, capsule and pill utilities, registration functions, and a large tail of legacy low-level wrapper names.
- The interface explicitly distinguishes safer convenience helpers such as `py_optionally`, `guarded_pyint_asint`, and `py_homogeneous_list_as_array` from lower-level, more direct accessors imported from legacy Pycaml conventions.
- The "ocaml pill" API (`register_ocamlpill_types`, `ocamlpill_type_of`, `check_pill_type`, `make_ocamlpill_wrapper_unwrapper`, `make_pill_wrapping`) is a notable compatibility data model for opaque OCaml values stored inside Python objects.

## Control Flow

1. The interface advertises a typical embedding flow: initialize Python, optionally define callback wrappers or registration tables, move data between OCaml and Python using the conversion helpers, and expose functions to Python through the registration helpers.
2. Callback-oriented control flow is made explicit by the signatures of `unpythonizing_function`, `python_interfaced_function`, and `python_pre_interfaced_function`, which encode argument validation and exception handling as reusable wrappers.
3. The long tail of `val py*` declarations shows that this interface also supports lower-level procedural usage where callers interact with Python largely through direct wrapper functions rather than the higher-level `Py` modules.

## Dependencies

- Depends on the implementation in `pycaml.ml`, which in turn depends heavily on `Py` and `Pywrappers`.
- Uses `Py.Object.t` as the concrete representation of `pyobject`, so it is not an independent binding layer.
- Exposes Python-version- and runtime-sensitive primitives inherited from pyml and the underlying C stubs.

## Integration Points

- This interface is the contract for legacy code still written against Pycaml naming rather than the newer pyml module hierarchy.
- It bridges into pyml's runtime, callback, execution, and capsule systems while preserving Pycaml surface compatibility.
- The interface's large low-level section suggests it also serves as a transitional boundary for code incrementally migrating toward the newer `Py` API.

## Risks

- The interface is exceptionally large and mixes high-level helpers with low-level wrapper functions, which makes safe usage discipline the caller's responsibility.
- Many declarations expose version-sensitive or unsafe runtime behavior without stronger typing than the original Pycaml API provided.
- The pill and generic wrap/unwrap APIs remain an avenue for breaking OCaml type safety if consumers use mismatched embedded values.
- Because the interface aims for compatibility, it may encode outdated Python 2 / Python 3 distinctions that remain visible even if only one runtime family is used in practice.

## Test and Build Signals

- The interface itself suggests a broad compatibility test surface: callback wrapping, profiling, pill typing, list/tensor conversion, string/Unicode handling, module import/execution, and direct low-level wrapper behavior.
- Version-sensitive declarations such as legacy string/unicode and Python 2-era wrapper names signal the need for runtime-matrix testing where supported.
- The existence of both convenience wrappers and direct primitive bindings makes regression testing important at two levels: compatibility semantics and raw wrapper correctness.
