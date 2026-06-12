# Research: sources/gcc/gcc/testsuite/jit.dg/test-global-set-initializer.c
## Purpose
Validates raw-data global initialization through `gcc_jit_global_set_initializer`, including small signed and unsigned arrays plus a larger 4 KB byte blob.

## Important APIs/Data Structures
Uses three host arrays, `test_blob1`, `test_blob2`, and `test_blob3`, as source data. The central APIs are `gcc_jit_context_new_global`, `gcc_jit_context_new_array_type`, `gcc_jit_global_set_initializer`, and `gcc_jit_result_get_global`.

## Control Flow
`create_code` creates three exported array globals, fills `test_blob3` procedurally, and copies each host buffer into the JIT global initializer. `verify_code` fetches the three globals from the compiled result and compares their bytes against the host arrays with `memcmp`.

## Dependencies
Depends on `libgccjit.h`, `harness.h`, and host C library helpers from `string.h`, `stdlib.h`, `stdio.h`, and `time.h`.

## Integration Points
This is a direct integration test for binary-data handoff between the host process and libgccjit’s static-data emission path.

## Risks
The main risks are size mismatches, element-count mistakes for non-byte arrays, and incorrect copying or padding in large initializers. Large blobs also stress any internal buffering limits.

## Test/Build Signals
The signal is byte-for-byte runtime validation: all three globals must round-trip through compilation and `gcc_jit_result_get_global` unchanged.
