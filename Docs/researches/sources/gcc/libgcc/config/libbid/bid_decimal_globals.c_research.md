# Research: sources/gcc/libgcc/config/libbid/bid_decimal_globals.c

## Purpose
`bid_decimal_globals.c` instantiates the thread-local decimal runtime state selected by `bid_conf.h` and, when enabled, exposes small accessors that bridge libbid's internal rounding/exception model to C-facing helper functions.

## Important APIs/Data Structures
- Thread-local globals:
  - `BID_THREAD _IDEC_round _IDEC_glbround = ROUNDING_TO_NEAREST;`
  - `BID_THREAD _IDEC_flags _IDEC_glbflags = EXACT_STATUS;`
  - optional `BID_THREAD _IDEC_exceptionmasks _IDEC_glbexceptionmasks`
  - optional `BID_THREAD _IDEC_excepthandling _IDEC_glbexcepthandling`
- Rounding accessors when `DECIMAL_GLOBAL_ROUNDING_ACCESS_FUNCTIONS` is enabled:
  - `__dfp_set_round(int mode)`
  - `__dfp_get_round(void)`
- Exception accessors when `DECIMAL_GLOBAL_EXCEPTION_FLAGS_ACCESS_FUNCTIONS` is enabled:
  - `__dfp_clear_except(void)`
  - `__dfp_test_except(int mask)`
  - `__dfp_raise_except(int mask)`

## Control Flow
The runtime logic is simple and conditional:
1. If global rounding is enabled, initialize `_IDEC_glbround` to nearest.
2. If global flags are enabled, initialize `_IDEC_glbflags` to `EXACT_STATUS`.
3. Accessor functions map external operations to internal state:
  - clear helpers mask off `FLAG_MASK`
  - test helpers translate internal exception bits to `fenv.h` `FE_*` bits
  - raise helpers translate `FE_*` inputs back into libbid exception bits and OR them into `_IDEC_glbflags`
4. If alternate exception handling is enabled, instantiate the auxiliary mask/info storage too.

## Dependencies
- Includes `bid_internal.h`.
- Includes `bid_gcc_intrinsics.h`.
- Includes `<fenv.h>` only when exception-flag accessor functions are enabled.
- Depends on configuration macros from `bid_conf.h` as seen through `bid_internal.h`.

## Integration Points
- `bid_conf.h` declares these globals and binds helper macros such as `rnd_mode` and `pfpsf` to them.
- `bid_flag_operations.c` manipulates the same global state through macro abstractions.
- All arithmetic and conversion routines built with global rounding/global flags implicitly consume this file's thread-local state.

## Risks
- The internal-to-`fenv.h` mapping must stay aligned with the rest of the runtime; otherwise exception tests or raises would report the wrong condition.
- TLS behavior depends on how `BID_THREAD` was configured. On targets without usable TLS, state becomes process-global or follows fallback behavior from the header.
- These helpers do not synchronize with the platform floating-point environment; they only manipulate libbid's own status store.

## Test/Build Signals
- Build-time coverage should include configurations that enable and disable the accessor blocks.
- Runtime tests should verify:
  - default rounding is nearest
  - clearing flags removes all IEEE-status bits
  - `FE_*` masks round-trip through `__dfp_raise_except` and `__dfp_test_except`
  - per-thread isolation holds when `BID_THREAD` expands to TLS storage
