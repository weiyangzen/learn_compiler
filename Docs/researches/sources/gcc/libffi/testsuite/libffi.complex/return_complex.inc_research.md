# Research: sources/gcc/libffi/testsuite/libffi.complex/return_complex.inc

## Purpose
Shared regression body for a simple complex-returning function that doubles its input and is invoked both directly and through `ffi_call` across a large range of real/imaginary values.

## Important APIs/Data Structures
- `return_c`: prints the incoming complex number and returns `2 * c`.
- `ffi_prep_cif`/`ffi_call`: caller-side complex return exercise.
- `cr`/`ci` loop variables: drive many different complex test cases rather than a single literal.
- `T_FFI_TYPE`, `T_C_TYPE`, `T_CONV`: variant macros supplied by a wrapper include.

## Control Flow
1. Prepare a one-argument complex-return CIF.
2. Iterate `cr` from `-127.0` to `126.0`, derive `ci` from it, and call `return_c` through `ffi_call`.
3. Call the same helper directly in C for each iteration and compare the complex result.

## Dependencies
- Depends on `ffitest.h`, `<complex.h>`, and a variant-specific type-definition include.
- Relies on libffi caller-side support for complex returns and the listed mixed signature.
- Uses direct C invocation as the reference behavior for comparison.

## Integration Points
- Shared by the precision-specific wrapper translation units.
- Provides caller-side complex return coverage with increasingly mixed signatures.
- Pairs naturally with the closure-based complex tests elsewhere in the directory.

## Risks
- The long loop gives broad coverage but can make failures verbose.
- Because both call paths execute the same helper many times, intermittent backend corruption may show up only for some values.
- This file covers only caller-side complex returns, not closures.

## Test/Build Signals
- No local DejaGNU directive is present; behavior is inherited from included test logic or the surrounding build system.
- Includes: `ffitest.h`, `complex.h`.
