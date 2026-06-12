# Research: sources/gcc/gcc/testsuite/gcc.target/riscv/sat/sat_arith_data.h

## Purpose
This header supplies the structured datasets used by the scalar saturation arithmetic run tests. It centralizes boundary-heavy unary and binary cases so each operation-specific test can reuse the same expected-value tables instead of embedding local fixtures.

## Important APIs/Data Structures
The core data structures are macro-generated structs such as `TEST_UNARY_STRUCT` and `TEST_BINARY_STRUCT`, plus array naming helpers like `TEST_UNARY_DATA` and `TEST_BINARY_DATA`. Representative macros include TEST_UNARY_STRUCT_NAME, TEST_UNARY_STRUCT_DECL, TEST_UNARY_STRUCT, TEST_BINARY_STRUCT_NAME, TEST_BINARY_STRUCT_DECL, TEST_BINARY_STRUCT_DECL_WRAP, TEST_BINARY_STRUCT, TEST_UNARY_DATA, TEST_UNARY_DATA_WRAP, TEST_BINARY_DATA, and 1 more. The concrete arrays contain edge values near signed and unsigned saturation boundaries across 8/16/32/64-bit widths.

## Control Flow
There is no runtime control flow in the header itself. Its role is declarative: define record layouts, emit typed arrays, and let the shared run harness iterate through the chosen table for each operation under test.

## Dependencies
The header is self-contained at the source level but is tightly coupled to `sat_arith.h` naming conventions and to the generic harness headers that expect `DATA`, `T`, and related macros to resolve to these declarations.

## Integration Points
Run tests such as `sat_s_add-run-*` include this file, bind `DATA` to a specific array via wrapper macros, and then include `scalar_sat_binary_run_xxx.h` to execute the generic comparison loop. That makes this header the shared oracle for the runtime saturation checks in this subset.

## Risks
The main risk is dataset drift: if expected values are wrong or incomplete, the tests can bless a broken optimization or miss a boundary regression. Macro-generated naming also means a typo can disconnect a test from its intended table without obvious compile errors.

## Test/Build Signals
This header has no standalone dg directives. Its correctness is reflected indirectly by whether run tests execute the expected number of cases and whether any dataset row triggers a mismatch in the shared binary harness.

