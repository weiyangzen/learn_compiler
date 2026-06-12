# Research: sources/gcc/libgcc/config/libbid/bid_conf.h

## Purpose
`bid_conf.h` is the configuration and ABI-shaping header for the `libbid` decimal runtime inside `libgcc`. It centralizes symbol renaming to `__bid_*` names, chooses calling conventions and global-state behavior, handles endianness-sensitive 128-bit returns, and provides macro templates used to generate large portions of the library's wrapper surface.

## Important APIs/Data Structures
- Public-to-internal symbol aliases such as `bid64_add -> __bid64_add`, `bid_to_dpd64 -> __bid_to_dpd64`, `round_const_table -> __bid_round_const_table`, and many more. This is the namespace-control layer that keeps `libgcc` symbols private/prefixed.
- Configuration types and globals:
  - `_IDEC_round`
  - `_IDEC_flags`
  - `extern BID_THREAD _IDEC_round _IDEC_glbround`
  - `extern BID_THREAD _IDEC_flags _IDEC_glbflags`
  - optional `_IDEC_glbexceptionmasks` and `_IDEC_glbexcepthandling`
- Default configuration selected in this file:
  - `DECIMAL_CALL_BY_REFERENCE 0`
  - `DECIMAL_GLOBAL_ROUNDING 1`
  - `DECIMAL_GLOBAL_ROUNDING_ACCESS_FUNCTIONS 1`
  - `DECIMAL_GLOBAL_EXCEPTION_FLAGS 1`
  - `DECIMAL_GLOBAL_EXCEPTION_FLAGS_ACCESS_FUNCTIONS 1`
- Calling/return macros:
  - `_RND_MODE_ARG`, `_RND_MODE_PARAM`
  - `_EXC_FLAGS_ARG`, `_EXC_FLAGS_PARAM`
  - `_EXC_MASKS_ARG`, `_EXC_MASKS_PARAM`
  - `_EXC_INFO_ARG`, `_EXC_INFO_PARAM`
  - `BID_RETURN`, `BID_RETURN_VAL`
  - `BIDECIMAL_CALL1/2/3` and specialized variants
- Endianness helpers:
  - `BID_BIG_ENDIAN`
  - `BID_HIGH_128W`, `BID_LOW_128W`
  - `HIGH_128W`, `LOW_128W`
  - `BID_SWAP128`
- Function-body generation macros such as `BID128_FUNCTION_ARG1`, `TYPE0_FUNCTION_ARGTYPE1`, and the small-integer conversion wrappers `BID_TO_SMALL_UINT_CVT_FUNCTION` / `BID_TO_SMALL_INT_CVT_FUNCTION`.

## Control Flow
This file is almost entirely preprocessor control flow. The major decision chain is:
1. Detect target endianness and define 128-bit word ordering.
2. If `IN_LIBGCC2` is active, install `libgcc` defaults for TLS globals and decimal-state behavior.
3. Normalize configuration macros with fallback defaults for non-`libgcc` builds.
4. Expand parameter-passing macros so every implementation file can be written once and compiled either with global state or explicit parameters.
5. Expand call-site and prolog macros so wrapper functions can forward arguments uniformly, including optional rounding mode, exception flags, masks, and info structures.

There is no runtime algorithm here; the effect is that all downstream decimal code compiles into different ABIs and state-management strategies from one codebase.

## Dependencies
- Includes `<dfp-machine.h>` for machine-specific decimal floating-point settings.
- Depends on compiler/platform macros such as `__FLOAT_WORD_ORDER__`, `__ORDER_BIG_ENDIAN__`, `HAVE_CC_TLS`, `USE_TLS`, and `IN_LIBGCC2`.
- Assumes types like `_IDEC_exceptionmasks` and `_IDEC_excepthandling` are provided through other headers included later via `bid_internal.h`.

## Integration Points
- `bid_decimal_globals.c` provides the thread-local definitions that this header only declares.
- `bid_flag_operations.c` relies on `rnd_mode`, `pfpsf`, and the parameter macros defined here.
- Conversion and arithmetic files use `BID_RETURN`, `HIGH_128W`/`LOW_128W`, and `BIDECIMAL_CALL*` forwarding macros.
- The large symbol-renaming block ties table definitions in `bid_convert_data.c` and `bid_decimal_data.c` to their exported `__bid_*` names.

## Risks
- Macro indirection is deep. A configuration mismatch across translation units would silently produce ABI or behavior inconsistencies.
- Endianness handling for 128-bit values is split between compile-time word-order constants and `BID_SWAP128`; mistakes here would corrupt all decimal128 interfaces.
- The generated wrapper macros hide a lot of control flow, which makes debugging parameter-passing bugs harder.
- Defaults are context-sensitive: `IN_LIBGCC2` changes behavior materially, so out-of-tree builds must match those assumptions deliberately.

## Test/Build Signals
- This header should be validated across both little-endian and big-endian targets.
- Builds with and without TLS support matter because `BID_THREAD` becomes either `__thread` or empty.
- A useful build signal is whether both global-state and explicit-parameter configurations compile cleanly, even though this file defaults to global rounding and global exception flags in the `libgcc` path.
