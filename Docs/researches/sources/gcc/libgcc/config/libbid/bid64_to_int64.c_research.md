# Research: sources/gcc/libgcc/config/libbid/bid64_to_int64.c

## Purpose
This file implements conversion from 64-bit BID-encoded decimal floating-point values to signed 64-bit integers for the libbid runtime. It covers ten rounding/exception-reporting variants: `bid64_to_int64_rnint`, `xrnint`, `floor`, `xfloor`, `ceil`, `xceil`, `int`, `xint`, `rninta`, and `xrninta`. The file is the signed 64-bit reference implementation that smaller signed conversion wrappers build on indirectly through related 32-bit helpers.

## Important APIs and Data Structures
- Public entry points are the ten `bid64_to_int64_*` functions, each available either by value or by reference depending on `DECIMAL_CALL_BY_REFERENCE`.
- `UINT64 x` is the raw BID64 payload; `x_sign`, `x_exp`, and `C1` are extracted from it after decoding the steering-bit layout.
- `BID_UI64DOUBLE` is used to derive the binary bit-length of `C1` via IEEE double exponent extraction, which then indexes `nr_digits`.
- `UINT128` temporaries (`C`, `P128`, `fstar`) support scaled comparisons and fixed-point reciprocal multiplication when removing decimal digits.
- Table dependencies include `nr_digits`, `ten2k64`, `ten2mk64`, `ten2mk128trunc`, `midpoint64`, `maskhigh128`, `shiftright128`, and `onehalf128`.
- Flag plumbing relies on `*pfpsf`, `INVALID_EXCEPTION`, `INEXACT_EXCEPTION`, and `BID_RETURN`.
- Sentinel invalid result is consistently `0x8000000000000000ull`, which is also the signed indefinite return value.

## Control Flow
- Every function starts with special-case rejection of NaN and infinity, raising `INVALID_EXCEPTION` and returning the indefinite sentinel.
- BID unpacking handles both encoding forms selected by `MASK_STEERING_BITS`; non-canonical significands are normalized to zero.
- Zero exits early without further work.
- All variants compute the decimal digit count `q` from `C1` and the unbiased exponent `exp = x_exp - 398`, then use `q + exp` as the primary magnitude classifier.
- Overflow checks differ by rounding mode:
  - nearest-even (`rnint`/`xrnint`) uses half-ULP boundaries around `[-2^63, 2^63)`;
  - floor/ceil/int variants shift those thresholds to match directed or truncating semantics;
  - ties-away (`rninta`/`xrninta`) uses strict `<` versus `<=` midpoint tests so exact 0.5 cases round away from zero.
- For `exp < 0`, conversion removes trailing decimal digits using reciprocal multiplication by `ten2mk64[ind - 1]`, then shifts by `shiftright128`. Variants either:
  - correct midpoint cases to even (`rnint`/`xrnint`);
  - increment truncated magnitude for negative floor or positive ceil when discarded digits are non-zero;
  - leave the truncated value unchanged for `int`/`xint`;
  - keep midpoint-away behavior for `rninta`/`xrninta`.
- `x*` variants mirror the non-`x` computations but additionally raise `INEXACT_EXCEPTION` whenever discarded fractional information changes the mathematical value.
- For `exp == 0`, the significand is returned exactly with sign applied.
- For `exp > 0`, the significand is scaled exactly by `ten2k64[exp]` after earlier overflow guards prove the product fits.

## Dependencies
- Direct include: `bid_internal.h`.
- Macro and constant dependencies: `MASK_NAN`, `MASK_INF`, `MASK_SIGN`, `MASK_STEERING_BITS`, `MASK_BINARY_EXPONENT1/2`, `MASK_BINARY_SIG1/2`, `MASK_BINARY_OR2`, `DECIMAL_CALL_BY_REFERENCE`, and `BID_RETURN`.
- Arithmetic helpers: `__mul_64x64_to_128MACH`.
- Shared runtime tables from libbid internals: `nr_digits`, `ten2k64`, `ten2mk64`, `ten2mk128trunc`, `midpoint64`, `maskhigh128`, `shiftright128`, `onehalf128`.

## Integration Points
- These functions are low-level libgcc/libbid conversion primitives used by decimal floating-point support code generated or called by GCC runtimes.
- They integrate with the library-wide floating-point status flag mechanism through `*pfpsf`.
- The file establishes behavior patterns reused across sibling conversion units such as the unsigned 32-bit and unsigned 64-bit implementations in adjacent files.
- Its exact invalid sentinel and exception semantics must remain aligned with callers that expect BID integer-conversion conventions.

## Risks
- The file is highly duplicated across ten variants; a correctness fix in one mode can be missed in others.
- Overflow boundary logic depends on hand-derived hexadecimal thresholds such as `0x50000000000000005` and `0x4fffffffffffffffb`; these are easy to mistranscribe or regress.
- The use of `double` only to infer bit-length is intentional but non-obvious; changing it without understanding exactness assumptions could break `q` classification.
- Non-canonical BID inputs are silently treated as zero after decode, which is a policy choice downstream code may rely on.
- The invalid sentinel equals `INT64_MIN`, so callers must consult exception flags to distinguish a legitimate converted minimum value from an invalid conversion result.

## Test and Build Signals
- There are no file-local tests or build directives in this source.
- Build integration signal is the inclusion of `bid_internal.h` and the consistent use of libbid helper tables/macros, indicating this is compiled as part of the libbid support library inside GCC/libgcc.
- Review-sensitive behaviors worth test coverage are:
  - NaN/infinity invalid handling;
  - non-canonical zero handling;
  - exact boundary cases near `-2^63`, `2^63 - 1`, and midpoint neighbors;
  - difference between `rnint` and `rninta`;
  - difference between `x*` and non-`x` variants on inexact inputs.
