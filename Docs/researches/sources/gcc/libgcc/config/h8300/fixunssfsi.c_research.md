# Research: sources/gcc/libgcc/config/h8300/fixunssfsi.c

## Purpose
Implements a custom `float` to unsigned-integer conversion helper for non-plain H8 variants because the generic `libgcc2.c` path becomes directly recursive under this target's type setup.

## Important APIs/Data Structures
- `__fixunssfsi(float)` handles the conversion with a small range split.
- A compile-time guard excludes plain `__H8300__`, which uses assembly elsewhere.

## Control Flow
For values below the chosen split point, the function casts directly. For larger positive values it subtracts a bias, converts the reduced magnitude, and then adds the bias back to avoid the recursive generic implementation path.

## Dependencies
Depends on H8 subtype predefines and the libgcc helper naming contract.

## Integration Points
This is the runtime conversion fallback used by GCC on non-plain H8 multilibs when unsigned float-to-int conversion is required.

## Risks
The implementation is intentionally narrow and assumes callers respect the usual libgcc domain constraints for negatives and huge out-of-range values.

## Test/Build Signals
Build signal is selection of this helper only on the intended multilibs. Runtime signal is conversion coverage around the split threshold and upper positive range.
