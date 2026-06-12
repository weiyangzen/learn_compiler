# Research: sources/gcc/gcc/testsuite/gcc.target/pru/abi-arg-struct.c

## Purpose
- Primary test mode is `run` under DejaGnu, so the file's role is to validate target-specific compiler behavior rather than provide reusable program logic.
- The file validates how PRU passes small structures through normal and variadic calls, making the ABI calling convention itself the subject under test.
- Local test commentary indicates intent such as: `Test call argument ABI: passing structs`.

## Important APIs/Data Structures
- `abort()` is the failure signaling API for runnable cases, collapsing any mismatch into a simple non-zero termination visible to DejaGnu.
- Important data structures are `struct S3`, `struct S7`, and `struct S8`, which are chosen to stress size-dependent passing conventions and variadic extraction.
- Defined functions/macros exposed to the test harness include `test3_struct`, `test3`, `test7_struct`, `test7`, `test8_struct`, `test8`, `main`.

## Control Flow
- `main` drives the scenario end-to-end, initializes representative inputs, invokes the target operation, and uses `abort()` or direct comparisons to signal failure.
- The test calls typed and variadic adapters, then checks each reconstructed field byte-by-byte to prove that caller and callee agree on layout and transport.
- At the harness level the flow is driven by directives: `dg-do run`.

## Dependencies
- Depends on the PRU backend and DejaGnu target handling; the test meaning comes from the embedded `dg-options`, `dg-do`, and final scan or size checks.
- Direct source dependencies are `stdarg.h`.

## Integration Points
- At runtime it relies on the DejaGnu execute harness to run the produced binary on hardware or an appropriate simulator.
- It integrates with the PRU calling convention implementation, argument expansion, and `va_arg` handling for aggregate types.
- The file directly composes with sibling test fixtures via `stdarg.h`.

## Risks
- Runtime checks assume the target effective-target predicate accurately represents executable support; mismatches show up as environment failures rather than logic bugs.
- Any backend change to aggregate passing, stack layout, or varargs lowering will surface here immediately.

## Test/Build Signals
- The main build signal is whether the file compiles/assembles/runs under the stated target constraints without violating any embedded diagnostic expectation.
- There are no explicit scan directives here, so the harness mainly checks success or failure of the requested compile/assemble/run step under the target gate.
