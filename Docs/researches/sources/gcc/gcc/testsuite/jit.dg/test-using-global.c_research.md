# Research: sources/gcc/gcc/testsuite/jit.dg/test-using-global.c
## Purpose
Validates interaction with exported, imported, and internal globals from generated code.

## Important APIs/Data Structures
Creates three globals with different linkage kinds: `exported_global`, `imported_global`, and `internal_global`. Emits exported function `test_using_global` that increments all three.

## Control Flow
`create_code` declares the three globals and emits a function that increments each by one and returns the internal counter. Host global `imported_global` provides the imported definition. `verify_code` retrieves the exported global, confirms zero-initialization, sets starting values for exported and imported globals, confirms that the internal global is not externally visible, calls the generated function twice, and checks all resulting values.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and the host-defined `imported_global`.

## Integration Points
This is a linkage and visibility test spanning three different global-storage classes plus host/JIT shared state.

## Risks
Incorrect linkage handling can make internal globals visible, fail to bind imported globals, or skip zero-initialization on exported globals.

## Test/Build Signals
Signals are runtime checks on visibility, zero-initial state, and increment behavior across two calls.
