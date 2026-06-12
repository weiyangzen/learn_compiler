# Research: sources/gcc/libgcc/config/libbid/bid_internal.h

## Purpose
This header is the core internal utility layer for libbid. It defines the low-level arithmetic macros, packing/unpacking helpers, encoding masks, lookup-table declarations, and inline normalization/underflow/overflow routines that the rest of the decimal runtime uses to implement BID32, BID64, and BID128 operations efficiently without depending on native wide-integer support.

## Important APIs/data structures
The file starts by defining a large macro toolbox for shifts (`__shr_128`, `__shr_128_long`, `__shl_128_long`), comparisons (`__unsigned_compare_gt_128`, `__unsigned_compare_ge_128`, `__test_equal_128`), addition/subtraction with carry and borrow, and multiplication across many widths (`__mul_64x64_to_128`, `__mul_128x128_full`, `__mul_128x128_to_256`, `__mul_256x256_to_512`, and larger variants). These macros are the basic big-integer engine used throughout libbid.

The file also defines the encoding constants and format bounds for decimal64, decimal128, and decimal32, including `DECIMAL_MAX_EXPON_64`, `DECIMAL_MAX_EXPON_128`, `DECIMAL_MAX_EXPON_32`, the exponent biases, `SPECIAL_ENCODING_MASK*`, `INFINITY_MASK*`, NaN masks, coefficient masks, and largest finite BID encodings. It declares the main table resources used by rounding and digit estimation: `round_const_table`, `reciprocals10_128`, `recip_scale`, `power10_table_128`, `estimate_decimal_digits`, `estimate_bin_expon`, `reciprocals10_64`, `round_const_table_128`, plus the larger `ten2k*`, `ten2mk*`, midpoint, mask, and `Kx*`/`Ex*m*` families for general rounding.

Key inline helpers include:
- BID64 helpers: `unpack_BID64`, `get_BID64`, `fast_get_BID64`, `fast_get_BID64_check_OF`, `very_fast_get_BID64`, `very_fast_get_BID64_small_mantissa`, and `get_BID64_UF`.
- BID128 helpers: `handle_UF_128_rem`, `handle_UF_128`, `unpack_BID128_value`, `unpack_BID128`, `get_BID128_very_fast_OF`, `get_BID128_very_fast`, `get_BID128_fast`, `get_BID128`, and `get_BID128_string`.
- BID32 helpers: `unpack_BID32`, `get_BID32`, and `very_fast_get_BID32`.

Supporting structures include `UINT384`, `UINT512`, `DEC_DIGITS`, `BID64_128`, `int_double`, `int_float`, and `BID_UI64DOUBLE`. The declaration of `bid_fma` is also important because it exposes a shared fused-multiply-add core parameterized by precision tags `P16` and `P34`.

## Control flow
The file’s main control-flow role is canonicalization and packing. `unpack_BID64`, `unpack_BID128`, and `unpack_BID32` separate sign, exponent, and coefficient, detect special encodings, and zero out non-canonical coefficients. The various `get_BID*` routines perform the inverse operation while enforcing exponent-range behavior. For BID64 and BID32, packing starts by correcting coefficients that rounded up to one extra decimal digit, then checks whether the exponent falls outside the representable range. Underflow paths divide by powers of ten using reciprocal multiplication, apply rounding-mode-specific midpoint handling, and set `UNDERFLOW_EXCEPTION` and `INEXACT_EXCEPTION` when appropriate. Overflow paths either return infinity or the largest finite value depending on rounding direction. Fast variants skip parts of that control flow when callers already know overflow/underflow cannot happen.

The BID128 path is similar but split across more helpers. `handle_UF_128` and `handle_UF_128_rem` centralize underflow processing for 128-bit coefficients, including sticky-bit support. `get_BID128` first normalizes the special `10^34` coefficient boundary, then dispatches to underflow handling, bounded rescaling for near-overflow cases, or infinity/largest-finite selection if the exponent still exceeds `DECIMAL_MAX_EXPON_128`. String-conversion packing gets a dedicated variant, `get_BID128_string`, because it uses a fixed local rounding policy and a slightly different overflow-recovery path.

At the macro level, control is deliberately table-driven. Division by `10^k` is generally implemented by multiplying with reciprocals and shifting. Digit counting estimates decimal length from a binary exponent and then corrects with threshold tables. Multiword products are assembled from 32-bit pieces so the code can run on targets without built-in 128-bit arithmetic.

## Dependencies
`bid_internal.h` includes `bid_conf.h` and `bid_functions.h`, so it depends on configuration macros, basic type definitions, and global rounding/exception conventions established elsewhere. Most of the external tables declared here must be defined in corresponding libbid source files; the header assumes those definitions exist and are kept in sync with the packing and rounding algorithms. The file is also sensitive to build-time feature macros such as `SET_STATUS_FLAGS`, `IEEE_ROUND_NEAREST`, and `IEEE_ROUND_NEAREST_TIES_AWAY`, which alter how much of the exception and midpoint logic is compiled.

## Integration points
Nearly every arithmetic, conversion, comparison, and formatting source in libbid depends on this header. Public entry points declared in `bid_functions.h` generally unpack operands using these helpers, perform arithmetic with these macros and tables, and repack results with `get_BID32`, `get_BID64`, or `get_BID128`. `bid_inline_add.h` builds directly on the tables and pack/unpack helpers defined here. The `bid_fma` declaration also makes this header the coordination point between low-level coefficient arithmetic and higher-level operation wrappers.

## Risks
This is a high-risk maintenance file because small defects propagate everywhere. A bad mask, exponent constant, reciprocal scale, or carry macro can corrupt arithmetic across the entire decimal runtime. The heavy macro style also raises readability and debugging costs, especially for signed/unsigned interactions and edge cases around carries or shifts by 64 bits. Another risk is policy duplication: the file contains multiple “fast” and “very fast” pack paths, separate BID32/BID64/BID128 underflow logic, and string-specific packing, so preserving consistent canonicalization and flag behavior requires discipline.

## Test/build signals
This header is central enough that build success alone is meaningful: if the macro layer or declarations drift, a wide range of libbid compilation units will fail. Strong runtime signals should include round-trip pack/unpack tests for canonical and non-canonical BID32/64/128 encodings, underflow and overflow tests under every rounding mode, table-boundary tests around `10^16`, `10^34`, and maximum exponents, and multiplication/division stress cases that exercise the wide-word macros. Because the file exposes both general and “fast” packing helpers, regression coverage should compare the fast variants against the full variants on inputs near their documented safety boundaries.
