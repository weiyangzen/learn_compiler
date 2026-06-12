# Research: sources/coccinelle/bundles/pyml/pyml-current/py.mli

## Purpose

`py.mli` is the public OCaml interface for pyml. It defines the supported embedding and interop surface exposed by `py.ml`, documenting how callers initialize Python, manipulate Python objects, invoke code, marshal data, manage exceptions, work with iterators and containers, use NumPy-backed helpers, and interact with the GIL.

## Important APIs and Data Structures

- The top-level lifecycle API is `initialize`, `finalize`, `on_finalize`, `is_initialized`, `is_debug_build`, `get_library_filename`, `version`, `version_major`, `version_minor`, and `version_pair`.
- Core types are exposed up front: `compare`, polymorphic `'a file`, `Object.t`, `input`, and the optimization enum used by compilation helpers.
- `module Object` is the foundational API surface, covering Python values, item/attribute access, truthiness, hashing, string conversions, calls, buffers, and reference-count access.
- Higher-level modules segment the API by domain: `Bool`, `Callable`, `Capsule`, `Class`, `Long`, `Int`, `Dict`, `Set`, `Err`, `Traceback`, `Eval`, `Float`, `Import`, `Iter`, `List`, `Mapping`, `Method`, `Module`, `Number`, `Run`, `Sequence`, `String`, `Bytes`, `Tuple`, `Type`, `Marshal`, `Array`, and `Gil`.
- The interface documents NumPy-oriented helpers in `module Array` through `numpy_api`, `pyarray_type`, `numpy`, and `numpy_get_array`, while also referencing a more general `Numpy` module elsewhere.

## Control Flow

1. The interface guides users into a strict lifecycle: call `initialize ()` first, perform all Python interactions through the exposed modules, and call `finalize ()` only when no other pyml API will be used afterward.
2. Many module signatures present paired operations in a layered way: safe option-returning lookups, error-raising `find_*` variants, constructors plus checkers, and conversion helpers around Python primitive/container types.
3. Control over code execution is segmented: `Import.compile`/top-level `compile` build code objects, `Run` executes strings/files/interactively, and `Module`/`Callable` provide the object-level invocation path.
4. The presence of `Gil.ensure`, `Gil.release`, and `Gil.with_lock` makes thread-sensitive control flow an explicit part of the API contract for embedding scenarios.

## Dependencies

- The interface depends on types declared in `Pytypes`, notably `pyobject`, `compare`, `input`, and `'a file`.
- It assumes the implementation provided by `py.ml` and the lower-level wrapper/C stub layers behind it.
- Documentation references Python's C API concepts directly, so callers are expected to understand or at least tolerate Python runtime semantics such as reference lifetimes, buffer views, module dictionaries, and GIL ownership.

## Integration Points

- `py.mli` is the contract consumed by all OCaml code using pyml directly; it is the primary stable boundary between pyml internals and downstream callers.
- The interface mentions both the array-specific NumPy bridge and the general Python object API, making it the connective surface for users who need to mix low-level object manipulation with high-level conveniences.
- `pycaml.ml` effectively implements an alternate compatibility facade on top of the modules declared here.

## Risks

- The interface is very broad. Even though it is organized into modules, the sheer surface area increases compatibility burden and makes accidental breakage costly.
- Some APIs intentionally expose unsafe or low-level behavior, such as capsule handling, channels passed into Python APIs, buffer accessors, and lifecycle-sensitive calls after initialization/finalization.
- The documentation reveals version-conditional behavior in several places, which means consumers can still write code that compiles but fails at runtime on different Python versions or builds.
- The interface references a `Numpy` module without defining it here, so consumers need to understand that the NumPy story spans multiple compilation units.

## Test and Build Signals

- The interface itself signals the expected test matrix: initialization/finalization, module import and execution, exception handling, type conversion, container operations, GIL control, and NumPy-backed sharing.
- Warnings in the comments around channels and lifecycle ordering point to important negative-path tests, especially segmentation-risk scenarios when C runtimes differ.
- The documented return shapes for option-based lookups, exception-raising variants, and `Gil.with_lock` provide stable observable behavior that should be covered by interface-level tests.
