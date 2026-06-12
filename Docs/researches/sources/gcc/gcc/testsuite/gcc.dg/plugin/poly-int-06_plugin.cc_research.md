# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-06_plugin.cc

## Purpose
This plugin exercises signedness and ordering helper tests over multiple coefficient types. It broadens coverage beyond a fixed coefficient count by checking behavior across `int`, `HOST_WIDE_INT`, `offset_int`, `widest_int`, and unsigned variants.

## Important APIs/Data Structures
`plugin_init` invokes `test_signed_2<T>()` for several signed integral representations and `test_ordered_2<T>()` for several unsigned ones. These helpers come from `poly-int-tests.h` and probe comparison and ordering semantics of two-coefficient poly-int values.

## Control Flow
The plugin runs all listed helper instantiations during initialization, in sequence, and returns if all assertions pass. Any assertion failure aborts the test early.

## Dependencies
It depends on `poly-int-tests.h`, GCC wide-int types, and standard plugin headers. `-O0` avoids optimization noise.

## Integration Points
This shard complements the numeric-count-focused poly-int plugins by emphasizing type-parameter diversity. It shares the same trivial driver source used for plugin loading.

## Risks
Because it spans several internal integer abstractions, it is sensitive to changes in wide-int semantics and comparison helpers. Lack of version checking is again a maintenance risk.

## Test/Build Signals
Successful signal is silent plugin initialization. Any violated ordering/signedness assertion surfaces as a compiler assertion failure.

