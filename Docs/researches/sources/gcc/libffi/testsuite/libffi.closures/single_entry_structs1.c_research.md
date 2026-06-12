# Research: sources/gcc/libffi/testsuite/libffi.closures/single_entry_structs1.c

## Purpose
Checks the special ABI treatment of a single-field struct on Emscripten-sensitive targets, covering direct native call, `ffi_call`, and closure invocation for the same tiny aggregate.

## Important APIs/Data Structures
- `A`: single-int struct used as the only by-value aggregate parameter and return type.
- `A_fn`: adds an `int` scalar to the embedded field and returns the updated struct.
- `A_gn`: closure adapter that forwards the scalar and struct arguments into `A_fn`.
- `ffi_prep_cif`, `ffi_call`, and `ffi_prep_closure_loc`: all three code paths are compared in one file.

## Control Flow
1. Call the native helper directly first and print the `0 res:` line to establish the baseline ABI-independent result.
2. Build the relevant `ffi_type` descriptor for the single-entry aggregate and invoke the helper through `ffi_call`.
3. Install the closure adapter and call the generated entry point, expecting the `1 res:` and `2 res:` lines to match the direct baseline.

## Dependencies
- Depends on `ffitest.h` and closure support from libffi.
- Targets ABIs, such as Emscripten, that treat single-member aggregates differently from larger structs.
- Uses tiny struct descriptors, which are often the first place where special-case ABI logic diverges from generic aggregate handling.

## Integration Points
- Compares three paths in one file: direct C call, `ffi_call`, and closure-generated call.
- Provides regression coverage for bindings that wrap scalar values inside nominal structs.
- The `0/1/2 res:` print pattern makes it easy to see whether only libffi paths fail or the helper logic itself is wrong.

## Risks
- Backends may special-case single-entry aggregates in ways that differ from normal nested-struct logic, so these tests complement the larger aggregate files.
- If the wrapper struct is flattened incorrectly, the result can look like a scalar ABI bug even though the source signature is aggregate-based.
- The files are intentionally small; they mainly guard ABI classification, not general algorithmic behavior.

## Test/Build Signals
- Contains DejaGNU directive `dg-do run `.
- Contains DejaGNU directive `dg-output "0 res: 43750" `.
- Contains DejaGNU directive `dg-output "\n1 res: 43750" `.
- Contains DejaGNU directive `dg-output "\n2 res: 43750" `.
- Includes: `ffitest.h`.
