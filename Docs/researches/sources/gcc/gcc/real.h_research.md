# Research: sources/gcc/gcc/real.h

## Purpose
`real.h` defines GCC's internal floating-point abstraction layer. It gives the compiler a target-independent `REAL_VALUE_TYPE` representation, describes target floating-point encodings through `real_format`, and declares the conversion, arithmetic, parsing, formatting, and constant-construction APIs implemented elsewhere.

## Important APIs/Data Structures
- `enum real_value_class`: classifies values as zero, normal, infinity, or NaN.
- `struct real_value` / `REAL_VALUE_TYPE`: packed internal representation with class, decimal/sign/signalling/canonical flags, unbiased exponent storage, and a fixed-width significand array.
- `struct real_format`: target format descriptor with encode/decode callbacks and semantic properties such as radix, precision, exponent range, NaN/Inf/denormal support, and rounding behavior.
- `real_format_for_mode`, `REAL_MODE_FORMAT`, `FLOAT_MODE_FORMAT`: map GCC machine modes to the active target format metadata.
- `format_helper`: lightweight adapter so APIs can accept either a mode or a direct `real_format *`.
- Conversion and rendering APIs: `real_convert`, `real_to_decimal`, `real_to_hexadecimal`, `real_to_target`, `real_from_target`, `real_from_string`, `real_from_integer`.
- Classification and arithmetic APIs: `HONOR_*`, `real_arithmetic`, `real_compare`, `real_is*`, `real_nextafter`, `real_powi`, `real_round*`.
- Constant exports: `dconst0`, `dconst1`, `dconstinf`, cached special constants like `dconst_pi()`, and tree integration helpers such as `build_real`.

## Control Flow
Most users enter through a mode or type, convert that to a `real_format` via `REAL_MODE_FORMAT` or `format_helper`, then call one of the declared helpers. Parsing and import flows go through `real_from_string`, `real_from_target`, or `real_from_integer`; arithmetic and comparison stay in internal form via `real_arithmetic` and `real_compare`; export flows render to text or target bytes via `real_to_*` APIs. Target-specific encoding is delegated through `real_format::encode` and `real_format::decode`, so the header establishes a common flow while leaving format-specific behavior to `real.cc` implementations and target format tables.

## Dependencies
- GCC core types such as `machine_mode`, `tree`, `rtx`, `wide_int`, and host-width macros like `HOST_BITS_PER_LONG`.
- Mode classification helpers like `FLOAT_MODE_P`, `DECIMAL_FLOAT_MODE_P`, and `TYPE_MODE`.
- Implementations in `real.cc` and some tree construction support in `tree.cc`.
- Target format instances exported as `ieee_*`, `decimal_*`, `arm_*`, `mips_*`, and other `real_format` descriptors.

## Integration Points
- Front ends and folders use `REAL_VALUE_TYPE` for constant folding and semantic checks.
- RTL code stores floating constants in `CONST_DOUBLE`, using the width/layout macros declared here.
- Target mode setup feeds `real_format_for_mode`.
- MPFR bridge code in `realmpfr.h`/`realmpfr.cc` converts between this internal representation and external arbitrary-precision math objects.
- Tree builders use `build_real` and `build_real_truncate` to wrap internal constants back into GCC IR.

## Risks
- The packed bitfield layout is intentionally constrained; a mismatch would break `REAL_VALUE_TYPE_SIZE` and `CONST_DOUBLE` overlay assumptions.
- Behavior depends heavily on mode semantics: NaNs, signed zero, infinities, denormals, and sign-dependent rounding all affect whether transformations are legal.
- `REAL_MODE_FORMAT` assumes callers provide valid float or decimal-float modes; misuse reaches `gcc_unreachable`.
- Target format metadata must stay consistent with encode/decode callbacks and with backend mode tables, or constant folding and object emission can diverge.

## Test/Build Signals
- `test_real_width` is a compile-time structural check that the guessed RTL storage width can hold `REAL_VALUE_TYPE`.
- The header is part of a broad ABI surface: many `extern` declarations indicate heavy link-time coupling with `real.cc`, `tree.cc`, and backend mode tables.
- No standalone tests live here; confidence comes from compiler bootstrap, constant-folding correctness, and the assertion/checking infrastructure around mode and format use.
