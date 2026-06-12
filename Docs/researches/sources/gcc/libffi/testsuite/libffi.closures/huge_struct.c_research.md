# Research: sources/gcc/libffi/testsuite/libffi.closures/huge_struct.c

## Purpose
Exercises libffi on an oversized mixed-field structure return path, covering both direct `ffi_call` invocation and closure dispatch for a 50-argument signature that mixes integers, floating-point values, `long double`, and pointers.

## Important APIs/Data Structures
- `BigStruct`: large return object with repeated scalar groups and pointer fields; it is mirrored into an `ffi_type` description with 50 elements.
- `test_large_fn`: computes a return struct by offsetting each incoming field group, making ABI corruption visible in printed output and post-call checks.
- `cls_large_fn`: closure trampoline that reconstructs all 50 incoming arguments from `void **args` and writes the `BigStruct` result into `resp`.
- `ffi_prep_cif`, `ffi_call`, `ffi_prep_closure_loc`, `ffi_closure_alloc`: core libffi APIs used to prepare the call interface, perform the call, and synthesize executable closure code.

## Control Flow
1. Build an `ffi_type` description for `BigStruct` plus a 50-entry argument vector covering the exact scalar sequence used by `test_large_fn`.
2. Call `test_large_fn` through `ffi_call`, print the returned struct, and compare the transformed values against the expected +1/+2/+3/+4/+5 offsets.
3. Install `cls_large_fn` as a closure with the same CIF and invoke the generated entry point as a native C function to re-run the same structure-return path through closure code.

## Dependencies
- Depends on `ffitest.h` for `CHECK`, `FFI_FN`, `__UNUSED__`, and the shared libffi test harness.
- Depends on `<inttypes.h>` because the expected output prints exact-width integer fields with `PRI*` format macros.
- Relies on libffi support for very large structure returns, large argument lists, `long double`, and executable closures.

## Integration Points
- Acts as a regression test for architecture-specific structure return lowering in libffi backends.
- Verifies that the same ABI description works both for `ffi_call` and closure-generated machine code.
- Its explicit pointer arithmetic on `char *` fields makes it sensitive to pointer-size and sign/zero extension mistakes in backend marshaling.

## Risks
- Any backend that misclassifies large aggregate returns or spills mixed scalar classes incorrectly will fail either the direct call or closure path.
- The test is sensitive to `long double` calling convention differences, which is why it carries target-specific `dg-options` and xfails.
- The manual 50-slot unpacking in `cls_large_fn` is intentionally repetitive; if the source changes, the closure unpack order must stay exactly aligned with the CIF.

## Test/Build Signals
- Contains DejaGNU directive `dg-output "1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2: 2 3 4 5 6 7 8 9 10 11 12 0x12345679 3 4 5 6 7 8 9 10 11 12 13 0x1234567a 4 5 6 7 8 9 10 11 12 13 14 0x1234567b 5 6 7 8 9 10 11 12 13 14 15 0x1234567c 6 7" `.
- Contains DejaGNU directive `dg-output "\nres: 2 3 4 5 6 7 8 9 10 11 12 0x12345679 3 4 5 6 7 8 9 10 11 12 13 0x1234567a 4 5 6 7 8 9 10 11 12 13 14 0x1234567b 5 6 7 8 9 10 11 12 13 14 15 0x1234567c 6 7" `.
- Contains DejaGNU directive `dg-output "\n1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2 3 4 5 6 7 8 9 10 11 0x12345678 1 2: 2 3 4 5 6 7 8 9 10 11 12 0x12345679 3 4 5 6 7 8 9 10 11 12 13 0x1234567a 4 5 6 7 8 9 10 11 12 13 14 0x1234567b 5 6 7 8 9 10 11 12 13 14 15 0x1234567c 6 7" `.
- Contains DejaGNU directive `dg-output "\nres: 2 3 4 5 6 7 8 9 10 11 12 0x12345679 3 4 5 6 7 8 9 10 11 12 13 0x1234567a 4 5 6 7 8 9 10 11 12 13 14 0x1234567b 5 6 7 8 9 10 11 12 13 14 15 0x1234567c 6 7" `.
- Includes: `inttypes.h`, `ffitest.h`.
- Has explicit `dg-output` checks for both the raw function printout and the post-call `res:` printout, in both direct-call and closure modes.
- Marks some ARM-family targets as expected failures and adds target-specific compiler options for PowerPC64 `long double` handling and warning suppression.
