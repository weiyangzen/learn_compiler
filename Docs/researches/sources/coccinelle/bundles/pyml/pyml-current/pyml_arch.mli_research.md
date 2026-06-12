# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_arch.mli

## Purpose

`pyml_arch.mli` is the narrow public interface for pyml's platform-abstraction module. It exposes only the platform enum and the file-descriptor conversion helper needed by higher-level code.

## Important APIs and Data Structures

- `type t = Windows | Mac | Unix` is the complete architecture/platform classification model exposed by the module.
- `val os : t` is the compile-time-selected platform value.
- `val fd_of_int : int -> Unix.file_descr` converts an integer into the platform-appropriate descriptor type.

## Control Flow

1. The interface itself has no executable logic, but it defines the contract that the generated implementation in `pyml_arch.ml.c` must satisfy.
2. Callers use `os` for platform branching and `fd_of_int` when passing descriptors into APIs that expect `Unix.file_descr`.

## Dependencies

- Depends on the implementation generated from `pyml_arch.ml.c`.
- Depends on the OCaml `Unix` module for the `Unix.file_descr` type.

## Integration Points

- `py.ml` is a direct consumer of this interface for OS-sensitive library-discovery behavior.
- The descriptor conversion helper is part of the plumbing between OCaml-side integers and lower-level runtime or C-wrapper calls.

## Risks

- The interface intentionally hides implementation detail, so any mismatch between platform detection and actual runtime requirements would only surface through consumers.
- The three-case enum may be too small for future platform-specific differentiation if pyml grows more specialized behavior.

## Test and Build Signals

- Successful compilation against `pyml_arch.ml.c` confirms the implementation matches this signature.
- Downstream behavior in OS-sensitive code, especially dynamic-library lookup and descriptor-based execution paths, acts as the practical runtime signal that this interface is being implemented correctly.
