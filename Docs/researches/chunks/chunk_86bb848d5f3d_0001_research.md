# Chunk Research: chunk_86bb848d5f3d_0001

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/distributions/landau.hpp`
Line range: 1-4150

## Scope

This chunk contains the header guard, includes, namespace setup, forward declaration of `landau_distribution`, and most of the `boost::math::detail` implementation for Landau distribution PDF, CDF, and quantile approximations. The code is template-only and GPU-annotated through `BOOST_MATH_GPU_ENABLED`. It is dominated by piecewise rational approximations for 53-bit and 113-bit precision paths.

The chunk ends mid-function in `landau_quantile_upper_imp_prec<RealType>(p, integral_constant<int, 113>)`, inside the branch for `ilogb(p) >= -64`; the rest of that branch, the remaining upper-tail quantile ranges, the public `landau_distribution` class, and public API wrappers are outside this chunk.

## APIs And Entry Points

- Forward declaration:
  - `template <class RealType, class Policy> class landau_distribution;`
- Positive-side PDF approximations:
  - `landau_pdf_plus_imp_prec<RealType>(x, integral_constant<int, 53>)`
  - `landau_pdf_plus_imp_prec<RealType>(x, integral_constant<int, 113>)`
- Negative-side PDF approximations:
  - `landau_pdf_minus_imp_prec<RealType>(x, integral_constant<int, 53>)`
  - `landau_pdf_minus_imp_prec<RealType>(x, integral_constant<int, 113>)`
- PDF dispatch and scaled distribution wrapper:
  - `landau_pdf_imp_prec<RealType>(x, tag)` selects positive or negative approximation at `x >= 0` / `x <= 0`.
  - `landau_pdf_imp<RealType, Policy>(dist, x)` validates distribution parameters and `x`, selects precision tag, transforms to standardized Landau coordinates, and divides by scale.
- Positive-side CDF-complement approximations:
  - `landau_cdf_plus_imp_prec<RealType>(x, integral_constant<int, 53>)`
  - `landau_cdf_plus_imp_prec<RealType>(x, integral_constant<int, 113>)`
- Negative-side CDF approximations:
  - `landau_cdf_minus_imp_prec<RealType>(x, integral_constant<int, 53>)`
  - `landau_cdf_minus_imp_prec<RealType>(x, integral_constant<int, 113>)`
- CDF dispatch and scaled distribution wrapper:
  - `landau_cdf_imp_prec<RealType>(x, complement, tag)` returns CDF or complement by choosing the side-specific approximation and applying `1 - value` where needed.
  - `landau_cdf_imp<RealType, Policy>(dist, x, complement)` validates inputs, selects precision tag, applies the standardized coordinate transform, and calls `landau_cdf_imp_prec`.
- Quantile approximations visible in this chunk:
  - `landau_quantile_lower_imp_prec<RealType>(p, integral_constant<int, 53>)`
  - `landau_quantile_lower_imp_prec<RealType>(p, integral_constant<int, 113>)`
  - `landau_quantile_upper_imp_prec<RealType>(p, integral_constant<int, 53>)`
  - Start of `landau_quantile_upper_imp_prec<RealType>(p, integral_constant<int, 113>)`, incomplete at the chunk boundary.

## Control Flow

The PDF and CDF code is split by sign first, then by precision tag. For non-negative standardized `x`, the `*_plus_imp_prec` functions use interval-specific rational approximations over `x < 1`, `2`, `4`, `8`, `16`, `32`, `64`, then logarithmic/exponent-range tail buckets selected with `ilogb(x)` and normalized with `log2(ldexp(...))`. For very large positive `x`, the PDF falls back to the Landau asymptotic `2 / (pi * x * x)`, while the positive-tail CDF complement falls back to `2 / (pi * x)`.

For negative standardized `x`, the `*_minus_imp_prec` functions use direct rational approximations over `[-1, 0]` and `[-2, -1)`, then compute a left-tail auxiliary value:

- `lambda_bias = log(pi / 2) + 1`
- `sigma = exp(-x * pi / 2 - lambda_bias)`
- PDF scale factor `s = exp(-sigma) * sqrt(sigma)`
- CDF scale factor `s = exp(-sigma) / sqrt(sigma)`

The negative tail then uses further rational factors over approximately `[-4, -2)`, a precision-dependent deeper interval (`[-5.1328125, -4)` for 53-bit, `[-6.875, -4)` for 113-bit), and returns `0` beyond that visible cutoff.

The distribution-level PDF/CDF wrappers perform the same sequence:

1. Read `location`, `scale`, and `bias` from `dist`.
2. Validate via Boost.Math detail helpers: `check_location`, `check_scale`, and `check_x`.
3. Derive `result_type`, policy precision, and a precision tag of 53 or 113 bits.
4. Reject unsupported precision at compile time with `static_assert`.
5. Transform `x` with `u = (x - location) / scale + bias`.
6. Evaluate the standardized approximation, with PDF additionally dividing by `scale`.

The lower-tail quantile functions are piecewise in probability `p`. For moderate probabilities they use direct rational approximations at breakpoints such as `p >= 0.375`, `0.25`, and `0.125`. For small `p`, they bucket by `ilogb(p)` and transform with `t = -log2(ldexp(p, k))`, where `k` changes by bucket. The 53-bit lower quantile covers buckets down to `ilogb(p) >= -1024`; the 113-bit lower quantile covers down to `ilogb(p) >= -16384` and otherwise returns a final asymptotic-style expression.

The upper-tail quantile functions mirror this probability-bucket structure but return positive-tail quantiles with formulas typically divided by `p`. The 53-bit upper-tail implementation is complete in this chunk, covering direct ranges down to `p >= 0.125`, logarithmic buckets through `ilogb(p) >= -64`, then a final `2 / (pi * p)` fallback. The 113-bit upper-tail implementation begins at line 3792 and is incomplete in this chunk; visible branches include `p >= 0.4375`, `0.375`, `0.25`, `0.125`, and logarithmic buckets for `ilogb(p) >= -4`, `-8`, `-16`, `-32`, and the start of `-64`.

## State And Data Ownership

- No dynamic allocation, ownership transfer, or persistent mutable state appears in this chunk.
- Approximation coefficients are function-local `BOOST_MATH_STATIC const RealType P[]` and `Q[]` arrays.
- All functions are templates and inline; state is limited to local temporaries such as `result`, interval transforms `t`, and tail helpers `sigma`/`s`.
- The wrapper functions depend on the not-yet-defined `landau_distribution` interface methods `location()`, `scale()`, and `bias()` through the forward declaration. The concrete class definition appears after this chunk.
- Error handling is policy-driven: validation helpers write to a local `result` and return early according to `Policy`.

## Dependencies

- Boost.Math configuration and portability:
  - `boost/math/tools/config.hpp`
  - `boost/math/tools/numeric_limits.hpp`
  - `boost/math/tools/tuple.hpp`
  - `boost/math/tools/type_traits.hpp`
  - `boost/math/tools/promotion.hpp`
- Numeric constants and helpers:
  - `boost/math/constants/constants.hpp`
  - `boost/math/tools/rational.hpp` for `tools::evaluate_polynomial`
  - `boost/math/tools/big_constant.hpp` for 113-bit coefficient literals when NVRTC is not active
- Distribution infrastructure:
  - `boost/math/distributions/complement.hpp`
  - `boost/math/distributions/detail/common_error_handling.hpp`
  - `boost/math/distributions/detail/derived_accessors.hpp`
  - `boost/math/policies/policy.hpp`
  - `boost/math/policies/error_handling.hpp`
  - `boost/math/distributions/fwd.hpp` outside `BOOST_MATH_HAS_NVRTC`
- Standard math via `BOOST_MATH_STD_USING`:
  - `ilogb`, `log2`, `ldexp`, `exp`, `sqrt`, and later wrappers' `log` indirectly through the distribution bias outside this chunk.

## Risks And Edge Cases

- Precision support is intentionally narrow. The wrappers only instantiate approximation paths for policy precision `<= 53` or `<= 113`; other known precisions map to tag `0` and fail the `static_assert`.
- The sign dispatch uses `if (x >= 0)`, `else if (x <= 0)`, and an `else` returning `quiet_NaN()`. The `else` is only reachable for unordered values such as NaN after `check_x` handling.
- Positive-tail approximations repeatedly use `ilogb(x)` and `ldexp(x, -k)`. The wrapper validation must ensure invalid values do not reach these branches, and extremely large finite values rely on the final asymptotic fallbacks.
- Negative-tail approximations intentionally underflow to `0` past precision-specific cutoffs. This is numerically pragmatic but means left-tail PDF/CDF become exactly zero before mathematical zero for finite `RealType`.
- CDF complement handling relies on side-specific routines returning opposite tails for `x >= 0` and direct lower CDF for `x <= 0`. Misusing `landau_cdf_plus_imp_prec` as a direct CDF would invert semantics.
- The line range ends in the middle of a coefficient table for the 113-bit upper quantile, so this chunk alone is not syntactically complete and cannot be compiled independently.

## Unresolved Cross-Chunk References

- `landau_quantile_upper_imp_prec<RealType>(p, integral_constant<int, 113>)` continues after line 4150. The denominator table, return expression for the `ilogb(p) >= -64` branch, deeper small-`p` branches, and final fallback are outside this chunk.
- `landau_quantile_imp_prec`, `landau_quantile_imp`, mode, median, entropy helpers, and all public `landau_distribution` APIs are outside this line range.
- The concrete `landau_distribution` class definition is outside this chunk, including constructor validation, storage for location/scale/bias, deduction guides, `pdf`, `cdf`, `quantile`, complement overloads, and undefined-statistic functions.
- The exact policy behavior of `check_location`, `check_scale`, `check_x`, and `check_probability` is provided by Boost.Math error-handling headers, not by this chunk.
