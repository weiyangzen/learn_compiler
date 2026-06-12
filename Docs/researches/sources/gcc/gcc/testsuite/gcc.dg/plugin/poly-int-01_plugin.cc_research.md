# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-01_plugin.cc

## Purpose
This plugin is the first instantiation of the shared poly-int test suite. It exercises helper routines, coefficient traits, non-polymorphic behavior, and endpoint representability in GCC’s `poly_int` infrastructure.

## Important APIs/Data Structures
The plugin includes `poly-int-tests.h`, which provides templated assertions over `poly_int`, `poly_coeff_traits`, and related helpers. The only local API is `plugin_init`, which calls `test_helper`, `test_poly_coeff_traits`, `test_nonpoly`, and `test_endpoint_representable`.

## Control Flow
On plugin load, `plugin_init` immediately executes the selected test helpers. Any failed assertion terminates through GCC’s `gcc_assert`, so there is no further control flow or pass registration.

## Dependencies
The file depends on GCC core headers and on the large shared template header `poly-int-tests.h`. It uses `-O0` because the tests are not performance-critical and should avoid optimization-related complications.

## Integration Points
This plugin is loaded by a trivial driver source (`poly-int-test-1.c`) and uses plugin initialization as a convenient entrypoint for unit-style checks of internal numeric abstractions.

## Risks
The plugin does no version checking and relies on GCC internal template APIs remaining stable. Any assertion failure aborts the compiler, which is acceptable for a selftest plugin but would be dangerous in general use.

## Test/Build Signals
Success is silent plugin initialization with no assertions. Failure would surface as an ICE/assertion from one of the invoked helper tests.

