# Research: sources/gcc/gcc/testsuite/gcc.dg/flex-array-counted-by-6.c

## Purpose
This testcase targets `flex-array-counted-by-6.c` under the `gcc.dg` harness. It belongs to `counted_by` attribute coverage and focuses on front-end validation or middle-end object-size reasoning for flexible array members. Test the attribute counted_by and its usage in * __builtin_dynamic_object_size: when the type of the flexible array member * is casting to another type. The primary harness action is run. It is further shaped by options such as -O2. The visible entry surface is centered on __attribute__, main, setup, malloc, report.

## Important APIs/data structures
- Functions or macro-generated entry points: __attribute__, main, setup, malloc, report.
- Typedefs under test: u16.
- Structs declared locally: info, foo.
- Attributes exercised directly: counted_by(data_len, __noinline__.
- GCC builtins referenced explicitly: __builtin_dynamic_object_size.
- `EXPECT`/`DONE` from `builtin-object-size-common.h` act as the runtime assertion layer for object-size expectations.

## Control flow
Execution or semantic triggering flows through __attribute__, main, setup, malloc, report. Visible statement flow includes 2 `return`. The runtime path typically performs setup allocation, mutates the counted field, then validates folded or computed object-size results with `EXPECT`.

## Dependencies
Direct includes: "builtin-object-size-common.h". Builtin dependencies: __builtin_dynamic_object_size. Attribute handling participates via counted_by(data_len, __noinline__. Runtime validation depends on the GCC testsuite helper header `builtin-object-size-common.h`, which supplies `EXPECT` and `DONE` macros. The file depends primarily on GCC front-end parsing, fixed-point or attribute semantics, and DejaGnu directive processing rather than project-local libraries.

## Integration points
`dg-do` contributes run. `dg-options` contributes -O2. This source integrates with the `counted_by` attribute rollout, mixing front-end acceptance rules with middle-end object-size propagation checks.

## Risks
Runtime assertions depend on target execution semantics, so backend lowering or constant-folding changes can surface as failures. Object-size expectations are tightly coupled to middle-end reasoning about observed allocation and counted-by metadata, which is brittle under analysis refactors. The testcase assumes current attribute validation and propagation rules; layout or type-checking changes may require synchronized updates across many similar tests.

## Test/build signals
Build/test signal summary: 46 source lines, 968 bytes, 1 `dg-do` markers, 1 `dg-options` markers, dynamic object size coverage, attribute-count propagation coverage.
