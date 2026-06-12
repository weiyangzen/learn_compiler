# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/settings.mli

## Purpose
This interface defines Menhir's global configuration surface after command-line parsing has completed.

## Important APIs/Data Structures
- It exposes the option enums `token_type_mode`, `construction_mode`, `print_mode`, `preprocess_mode`, `infer_mode`, and `dollars`.
- It publishes immutable configuration values such as `filenames`, `token_type_mode`, `construction_mode`, `trace`, `timings`, `table`, `inspection`, `cmly`, `coq`, and `infer`.
- It also exposes derived output-routing values like `base` and `stdlib_filename`, plus option-specific payloads like `compile_errors`, `compare_errors`, `update_errors`, and `echo_errors`.

## Control Flow
- Interface-only file. Its main role is to specify which settings are available after initialization and what shape each exported option takes.

## Dependencies
- Mentions `StringSet.t` for ignored token configuration.
- Otherwise uses plain OCaml types, booleans, strings, and option types to keep downstream modules decoupled from parser internals.

## Integration Points
- This is the central contract imported by code generation, timing, interpretation, and analysis modules.
- The interface reveals which decisions are considered global policy rather than local function parameters.

## Risks
- Because many values are plain globals, consumers can easily become tightly coupled to command-line semantics.
- The interface does not encode higher-level invariants such as "`inspection` implies `table`"; callers must trust the implementation to enforce them before export.

## Test/Build Signals
- The breadth of the signature signals that `Settings` is foundational infrastructure touched by most end-to-end runs.
- Stability of variant constructors and exported names matters for any module pattern-matching on configuration modes.
