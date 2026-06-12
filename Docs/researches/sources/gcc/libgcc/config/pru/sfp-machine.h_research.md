# Research: sources/gcc/libgcc/config/pru/sfp-machine.h

## Purpose
This header configures GCC soft-fp for the TI PRU target, including arithmetic backends, NaN handling, endianness, and ABI renaming of helper symbols.

## Important APIs/Data Structures
- Word/type settings: `_FP_W_TYPE_SIZE 32`, `_FP_W_TYPE`, `_FP_WS_TYPE`, `_FP_I_TYPE`.
- Arithmetic engine selectors: `_FP_MUL_MEAT_*`, `_FP_DIV_MEAT_*`.
- NaN policy macros: `_FP_NANFRAC_*`, `_FP_NANSIGN_*`, `_FP_CHOOSENAN`, `_FP_KEEPNANFRACP`, `_FP_QNANNEGATEDP`.
- Endianness selection via `_BIG_ENDIAN` and `__BYTE_ORDER`.
- `strong_alias` macro.
- Extensive helper renames from generic libgcc names to `__pruabi_*`.

## Control Flow
- Mostly compile-time configuration.
- `_FP_CHOOSENAN` picks one operand’s NaN payload, preferring a non-quiet source when exactly one is quiet.
- The rename block maps arithmetic, conversion, and comparison helpers into PRU ABI names while leaving some compare helpers as GNU names intentionally.

## Dependencies
- Depends on the generic soft-fp framework and on PRU ABI naming rules.
- Uses `umul_ppmm` and generic soft-fp division helpers provided elsewhere.

## Integration Points
- Central configuration header for all PRU soft-fp source files.
- Defines the public symbol surface seen by PRU programs using software floating point.

## Risks
- The comment “Someone please check this” around `_FP_CHOOSENAN` is a maintenance warning: NaN policy may be fragile.
- Endianness assumptions affect packing/unpacking of floating values.
- Helper renaming must stay synchronized with ABI docs and `pru-abi.h`.

## Test/Build Signals
- Critical signals are software-float arithmetic correctness, NaN propagation, endianness-sensitive conversions, and symbol-name verification in built objects.
