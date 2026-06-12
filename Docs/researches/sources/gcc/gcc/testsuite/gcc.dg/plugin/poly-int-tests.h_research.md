# Research: sources/gcc/gcc/testsuite/gcc.dg/plugin/poly-int-tests.h

## Purpose
This header is the shared test library for the poly-int plugin suite. It centralizes a large collection of templated assertions over GCC’s `poly_int` types so the individual plugin translation units can instantiate focused subsets without duplicating code.

## Important APIs/Data Structures
The header defines assertion macros (`ASSERT_TRUE`, `ASSERT_KNOWN_EQ`, etc.), `coeff_helper` and `poly_helper` template helpers, and a broad set of test functions such as `test_helper`, `test_poly_coeff_traits`, `test_constants`, arithmetic tests, alignment tests, equality/inequality tests, ordering tests, and representability checks. The underlying data structures are GCC internal numeric types including `poly_int<N, C>`, `wide_int`, `offset_int`, and `widest_int`.

## Control Flow
There is no top-level control flow in the header itself. Instead, individual plugins call selected template functions from `plugin_init`, causing the relevant assertions to execute immediately at plugin load time. Many helpers branch on `N` or rely on compile-time type properties to express expected behavior for different coefficient counts.

## Dependencies
The header depends on GCC internals made visible through the including plugin translation units, especially the `poly_int` and wide-int machinery plus `gcc_assert`. It is not self-sufficient and assumes the includer has already brought in the appropriate GCC core headers.

## Integration Points
Every `poly-int-*_plugin.cc` file in this work item consumes this header. It is the substantive implementation behind that entire plugin family and acts like a lightweight internal unit-test framework.

## Risks
Because it directly encodes expected semantics for many internal numeric helpers, it will need updates whenever those semantics legitimately evolve. It is also assertion-heavy, so a single mismatch aborts the compiler and can make fault localization depend on which shard executed first.

## Test/Build Signals
Signals are all assertion-based. Successful use means every called helper returns without tripping `gcc_assert`; failures expose the first violated invariant in the selected plugin shard.

