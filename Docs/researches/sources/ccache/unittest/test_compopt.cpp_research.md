# Research: sources/ccache/unittest/test_compopt.cpp

## Purpose
This file validates classification logic for compiler options in `ccache/compopt.hpp`. It checks whether option-table metadata correctly describes flags that affect preprocessing, compiler output, direct mode, argument consumption, and path handling.

## Important APIs/data structures
- `compopt_verify_sortedness_and_flags()` validates the internal option table.
- `compopt_affects_cpp_output`, `compopt_affects_compiler_output`, `compopt_too_hard`, and `compopt_too_hard_for_direct_mode` classify options.
- `compopt_takes_path`, `compopt_takes_arg`, and `compopt_prefix_takes_path` validate option argument semantics.

## Control flow
The suite is a flat set of focused classification tests. It first asserts table consistency, then probes representative flags and prefixes, including negative cases for unknown flags or near-matches. Prefix-based tests ensure functions distinguish exact prefixes from similar but invalid strings.

## Dependencies
It depends on `ccache/compopt.hpp`, doctest, and iostream only for doctest stringification support.

## Integration points
These helpers feed argument parsing and cacheability decisions elsewhere in ccache. The sortedness check protects the lookup table implementation, while the flag-behavior tests protect direct-mode and preprocessing-mode policy.

## Risks
This suite is tightly coupled to the curated option table. Any new compiler flag or reclassification requires updating the tests. Coverage is representative, not exhaustive, so regressions could still hide in untested option families.

## Test/build signals
The `compopt` suite is a cheap unit-level signal that option metadata remains internally consistent and that common flag behaviors have not drifted.
