# Research: sources/gcc/gcc/testsuite/jit.dg/test-alignof.c

## Purpose
This runtime testcase checks libgccjit support for querying type alignment and using the result in generated code.

## Important APIs/Data Structures
- Uses libgccjit type objects plus `alignof`-style reflection APIs from the JIT type system.
- Builds generated code that exposes alignment values through executable functions rather than static inspection alone.
- `verify_code` compares returned results against native expectations.

## Control Flow
- `create_code` constructs one or more functions that compute alignment-related results from JIT types.
- The harness compiles the context and `verify_code` invokes the generated entrypoints.
- Assertions compare generated values to host/compiler-known alignment facts.

## Dependencies
- Depends on libgccjit reflection/type APIs and `harness.h`.
- Semantics are tied to the host ABI because alignment is target dependent.

## Integration Points
- Complements `test-alignment.c` by checking introspection of alignment, not just behavior of aligned field access.
- Useful for embedders that need layout metadata from the API.

## Risks
- Alignment is platform specific, so the test must carefully compare against native expectations rather than hard-coded universal values.
- Reflection and layout codepaths can diverge internally.

## Test/Build Signals
- Runtime equality between JIT-reported and native alignment values is the main pass signal.
- File location in the non-failing set indicates this reflection path should be stable across supported targets.
