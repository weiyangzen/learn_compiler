# Research: sources/gcc/gcc/sreal.h

## Purpose
Defines the `sreal` class, a normalized scaled-real representation for cheap approximate arithmetic inside GCC.

## Important APIs/Data Structures
- Constants such as `SREAL_PART_BITS`, `SREAL_MIN_SIG`, `SREAL_MAX_SIG`, and `SREAL_MAX_EXP` define the normalized numeric envelope.
- `class sreal` stores a signed significand `m_sig` and exponent `m_exp`.
- Public operators cover arithmetic, comparison, unary negation, shifting, streaming, and conversions to integer or `double`.
- Inline normalization helpers `normalize`, `normalize_up`, and `normalize_down` enforce representation invariants.

## Control Flow
Most hot-path control flow is inline here. Construction immediately normalizes incoming `(sig, exp)` pairs. `shift` handles pure exponent adjustment with checking assertions. `normalize` dispatches between zero, overflowed-significand, underflowed-significand, and already-normal cases. `normalize_up` left-shifts small magnitudes until they enter range or underflow to canonical zero; `normalize_down` right-shifts large magnitudes with rounding and saturation on exponent overflow.

## Dependencies
Requires GCC-wide integer helpers like `absu_hwi` and `floor_log2`, plus standard types such as `int64_t` and `FILE`. Out-of-line behavior is implemented in `sreal.cc`.

## Integration Points
This header provides the full inline contract needed by optimization code to compare and combine heuristic numeric quantities without paying for full arbitrary-precision or IEEE semantics. Streaming declarations connect it to GCC’s LTO machinery.

## Risks
The header exposes a compact API that looks arithmetic-friendly, but it intentionally truncates semantics. Callers who treat `sreal` as exact math will get wrong intuitions around saturation, zero canonicalization, and rounding during normalization. The invariant that zero is represented as `sig == 0 && exp == -SREAL_MAX_EXP` is especially important for equality and serialization.

## Test/Build Signals
The header itself has no tests, but many invariants are protected by checking assertions and exercised by the selftests in `sreal.cc`.
