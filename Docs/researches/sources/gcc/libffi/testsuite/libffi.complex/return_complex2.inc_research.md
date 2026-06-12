# Research: sources/gcc/libffi/testsuite/libffi.complex/return_complex2.inc

## Purpose
Shared regression body for a mixed complex-returning function that takes three complex values plus one unsigned integer, using a `volatile` local result to discourage optimization from hiding ABI issues.

## Important APIs/Data Structures
- `return_c`: sums `c1`, `c2`, `in3`, and `c4` into a `volatile` complex temporary and returns it.
- `ffi_prep_cif`/`ffi_call`: invoke the mixed complex signature through libffi.
- `volatile _Complex T_C_TYPE r`: makes the helper closer to a real ABI boundary by forcing materialization of the return value.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: variant macros supplied by a wrapper include.

## Control Flow
1. Prepare a four-argument CIF with three complex values and one unsigned integer.
2. Invoke `return_c` through `ffi_call` and compare against a direct C call.
3. Print both complex results and require exact equality.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a variant-specific type-definition include.
- Relies on libffi caller-side support for complex returns and the listed mixed signature.
- Uses direct C invocation as the reference behavior for comparison.

## Integration Points
- Shared by the precision-specific wrapper translation units.
- Provides caller-side complex return coverage with increasingly mixed signatures.
- Pairs naturally with the closure-based complex tests elsewhere in the directory.

## Risks
- The `volatile` local is intentional; removing it could let optimization hide some calling/return issues.
- One initializer uses `128.0 + 256.0` without `I`, so the second complex argument is intentionally real-only.
- This file targets caller-side return handling, not closures.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `complex.h`.
