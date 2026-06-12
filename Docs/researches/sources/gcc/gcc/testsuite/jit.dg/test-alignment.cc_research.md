# Research: sources/gcc/gcc/testsuite/jit.dg/test-alignment.cc

## Purpose
This is the C++ API counterpart to `test-alignment.c`. It verifies that the `libgccjit++` wrapper exposes alignment-aware type construction and that the generated code behaves identically to the C API version.

## Important APIs/Data Structures
- Uses `gccjit::context`, `gccjit::type::get_aligned`, `new_field`, `new_struct_type`, `new_function`, and `block` methods.
- Mirrors native aligned structs `s2` through `s128` for runtime verification.
- Helper `create_aligned_code` and verifier logic parallel the C version closely.

## Control Flow
- `create_code` emits aligned reader/writer pairs for several alignments.
- Generated writers assign fixed values and call readers.
- `verify_code` resolves the symbols via `gcc_jit_result_get_code` and checks runtime behavior on native struct instances.

## Dependencies
- Depends on `libgccjit++.h`, the C result API, and `harness.h`.
- Uses native host C++ struct declarations as the layout baseline.

## Integration Points
- Confirms feature parity between the C and C++ bindings for alignment support.
- Useful for ensuring the C++ wrapper stays in sync with underlying type APIs.

## Risks
- Wrapper drift is the main risk: the underlying C API may work while the C++ convenience layer regresses.
- Alignment behavior remains ABI-sensitive across targets.

## Test/Build Signals
- Runtime pass demonstrates both wrapper-level IR construction and backend layout correctness.
- The mirrored structure of the C and C++ tests makes regressions easy to localize to the binding layer.
