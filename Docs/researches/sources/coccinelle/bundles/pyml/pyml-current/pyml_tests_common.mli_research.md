# Research: sources/coccinelle/bundles/pyml/pyml-current/pyml_tests_common.mli

## Purpose
`pyml_tests_common.mli` is the public interface for the PyML test harness. It constrains what test modules can see and codifies the registration and execution contract.

## Important APIs/Data Structures
- Exposes `type status = Passed | Failed of string | Disabled of string`.
- Exposes `add_test`, `use_version`, `enable_only_on_unix`, `launch_tests`, and `main`.
- The interface keeps internal mutable details such as the queue and failure flag hidden.

## Control Flow
- The file itself contains no runtime logic.
- Its control role is to define the minimal API that test modules rely on:
  register tests,
  optionally gate tests to Unix,
  access the selected version reference,
  and run the harness entry point.

## Dependencies
- Depends only on OCaml signature syntax and the implementation in `pyml_tests_common.ml`.

## Integration Points
- `pyml_tests.ml` compiles against this interface rather than the implementation’s full internal structure.
- The exposed `use_version` reference is an intentional integration seam between argument parsing in `main` and test logic that needs to reinitialize Python consistently.

## Risks
- Exposing `use_version` as a mutable reference makes test code couple to harness state.
- The signature does not document exception behavior or output semantics, so those remain implementation-defined.

## Test/Build Signals
- The interface is a build contract signal.
  If the implementation drifts from this API, the test module compilation will fail.
