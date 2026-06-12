# Research: sources/gcc/libdecnumber/decExcept.c

## Purpose
`decExcept.c` provides a minimal internal exception-flag facility for decimal floating-point support code. It is explicitly documented as non-production support used for testing libgcc functions rather than a complete floating-point exception implementation.

## Important APIs/Data Structures
The file exposes three functions: `__dfp_clear_except`, `__dfp_test_except`, and `__dfp_raise_except`. The only internal state is the file-local static integer `__dfp_except_flags`, which acts as a dummy sticky exception register.

## Control Flow
Runtime behavior is straightforward:

- `__dfp_clear_except` resets the static flag word to zero.
- `__dfp_test_except` masks the stored flags with a caller-provided bitmask and returns the result.
- `__dfp_raise_except` ORs incoming flags into the sticky word.

There is no interaction here with the real process floating-point environment despite including `<fenv.h>`; the implementation is entirely in-process bookkeeping.

## Dependencies
The file includes `<fenv.h>`, `dconfig.h`, `decContext.h`, and `decExcept.h`. Only `decExcept.h` is functionally central in the visible code because it advertises the helper interface and associated macros. The other includes suggest this module lives in the same configuration and exception namespace as the rest of the decimal support library.

## Integration Points
This source backs the macros declared in `decExcept.h`, especially `DFP_HANDLE_EXCEPTIONS(A)`, which expands to `__dfp_raise_except(A)`. It is a test-oriented bridge between decimal exception conditions and a simplified flag store that other runtime helpers can query during libgcc validation.

## Risks
The file comment is the main warning: this support is not sufficient for real use. The static global state is not thread-safe, is process-local rather than hardware-backed, and does not interact with actual host exception facilities. Code that accidentally relies on this behavior in production would get incomplete and potentially misleading exception semantics.

## Test/Build Signals
The implementation is clearly aimed at testing: the comment says so directly, and the functions only simulate sticky exception bits. Since the code is tiny, validation should cover clear, raise, and masked test behavior, especially repeated raises and zeroing. The lack of any true `fenv` calls is also a build signal that host exception support is intentionally stubbed here.
