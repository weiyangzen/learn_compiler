# Chunk Research: chunk_bc09f4e2f8d6_0002

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/distributions/landau.hpp`
Line range: 4151-4642

## Scope

This chunk is the final segment of Boost.Math's Landau distribution header. It starts inside the 113-bit upper-tail quantile implementation, finishes the quantile dispatch and scaling layer, defines mode/median/entropy helpers, declares the public `landau_distribution` class, exposes public free functions for distribution operations, and closes the `boost::math` namespaces and include guard.

The range is not a standalone function at its start: lines 4151-4180 continue a coefficient table and result expression for an `else if (ilogb(p) >= -64)` branch whose branch header and early coefficients are before this chunk. The chunk then includes all lines through `#endif // BOOST_STATS_LANDAU_HPP`.

## APIs And Exported Surface

- `detail::landau_quantile_imp_prec(const RealType& p, bool complement, integral_constant<int, 53>)` and the 113-bit overload choose lower-tail or upper-tail quantile approximations based on `p` and whether the caller requested a complemented probability.
- `detail::landau_quantile_imp(const landau_distribution<RealType, Policy>& dist, const RealType& p, bool complement)` validates distribution parameters and probability, selects a precision tag, calls `landau_quantile_imp_prec`, and transforms the standard Landau variate into the distribution's location/scale convention.
- `detail::landau_mode_imp_prec<RealType>(integral_constant<int, 53/113>)`, `detail::landau_median_imp_prec<RealType>(...)`, and `detail::landau_entropy_imp_prec<RealType>(...)` provide hard-coded constants for standard Landau mode, median, and entropy at double and quad-style precision.
- `detail::landau_mode_imp`, `detail::landau_median_imp`, and `detail::landau_entropy_imp` validate inputs, select precision tags, and apply location/scale/bias transforms where relevant.
- `landau_distribution<RealType = double, Policy = policies::policy<> >` is the public distribution class. It exposes `value_type`, `policy_type`, a location/scale constructor, and accessors `location()`, `scale()`, and `bias()`.
- `typedef landau_distribution<double> landau;` provides the default double-precision alias.
- C++17 deduction guides promote one- and two-argument constructor inputs through `boost::math::tools::promote_args`.
- Public free functions exported in `boost::math` include `range`, `support`, `pdf`, `cdf`, `quantile`, complement overloads of `cdf` and `quantile`, `mean`, `variance`, `mode`, `median`, `skewness`, `kurtosis`, `kurtosis_excess`, and `entropy`.

## Control Flow

- Lines 4151-4180 finish an upper-tail, 113-bit rational approximation branch for small `p` values with exponent at least `-64`. The visible code completes the `P` coefficient array, defines the `Q` array, and sets `result = evaluate_polynomial(P, t) / (evaluate_polynomial(Q, t) * p)`.
- Lines 4182-4229 add the next 113-bit upper-tail branch for `ilogb(p) >= -128`. It computes `t = -log2(ldexp(p, 64))`, evaluates 18-term numerator and denominator coefficient arrays, and divides by `p` as part of the tail quantile approximation.
- Lines 4231-4233 provide the final asymptotic fallback for even smaller probabilities: `result = 2 / (pi<RealType>() * p)`. The function then returns `result` at line 4235.
- The two `landau_quantile_imp_prec` overloads use the same routing:
  - if `p > 0.5`, invert to `1 - p` and swap tail behavior so non-complement quantile uses the upper-tail implementation while complemented quantile uses the lower-tail implementation.
  - if `p <= 0.5`, non-complement uses the lower-tail implementation and complement uses the upper-tail implementation.
- `landau_quantile_imp` has validation guards for location, scale, and probability. Any failed check returns the policy-produced `result` immediately. On success it builds a precision tag from `policies::precision`, rejects unsupported precision with `static_assert`, and computes `location + scale * (standard_quantile - bias)`.
- `landau_mode_imp` and `landau_median_imp` mirror the quantile scaling path but validate only location and scale, then apply `location + scale * (standard_constant - bias)`.
- `landau_entropy_imp` validates only scale, selects the same precision tag, and returns `standard_entropy + log(scale)`.
- The public API functions after the class are mostly one-line delegators into `detail::*_imp` helpers. Undefined moment/statistic APIs deliberately instantiate `Policy::assert_undefined_type`, `static_assert`, and `policies::raise_domain_error`.

## State And Data Effects

- The chunk defines no global mutable state. Numeric approximation coefficients are local `BOOST_MATH_STATIC const RealType` arrays inside inline template functions.
- `landau_distribution` instances store three `RealType` fields:
  - `mu`: location parameter.
  - `c`: scale parameter.
  - `location_bias`: cached bias equal to `-2 / pi * log(c)`.
- The constructor validates `l_location` and `l_scale` through policy-aware error handling, then computes `location_bias`. The object is otherwise immutable through the public API because only const-value accessors are provided.
- Distribution functions treat the Landau implementation as a standardized distribution plus affine/bias transform. Quantile, mode, and median subtract the cached bias inside the scaled standardized value; entropy adds `log(scale)`.
- `range` and `support` synthesize endpoint pairs at call time. For types with infinity they return `(-inf, +inf)`; otherwise they return finite maximum bounds using `boost::math::tools::max_value`.
- Undefined statistics (`mean`, `variance`, `skewness`, `kurtosis`, and `kurtosis_excess`) have no mathematical state to compute. Their implementations exist to make invalid use fail through Boost.Math policy machinery.

## Dependencies

- Numeric approximation machinery depends on `tools::evaluate_polynomial`, `BOOST_MATH_BIG_CONSTANT`, `BOOST_MATH_STATIC`, and standard math functions made visible by `BOOST_MATH_STD_USING` such as `log`, `log2`, `ldexp`, and `ilogb`.
- Constants and numeric limits come from Boost.Math facilities: `constants::pi<RealType>()`, `boost::math::numeric_limits`, and `tools::max_value`.
- Validation and error behavior depend on `detail::check_location`, `detail::check_scale`, `detail::check_probability`, `policies::precision`, `policies::raise_domain_error`, and the `Policy` template parameter.
- Type selection depends on `tools::promote_args<RealType>::type` and `boost::math::integral_constant<int, ...>` precision tags. Only precisions up to 53 and 113 bits are implemented.
- Public complement overloads depend on `complemented2_type<landau_distribution<RealType, Policy>, RealType>` from Boost.Math's distribution complement support.
- The class was forward-declared earlier in the file so `detail` helpers can accept `landau_distribution<RealType, Policy>` before the public class body appears in this chunk.
- Earlier chunks define `landau_pdf_imp`, `landau_cdf_imp`, `landau_quantile_lower_imp_prec`, and the beginning of `landau_quantile_upper_imp_prec`; public wrappers in this chunk rely on those definitions.

## Risks And Failure Modes

- The first visible code starts inside a coefficient table. Any independent review of lines 4151-4180 must include the previous chunk to verify the branch threshold, `t` transform, full numerator length, and all coefficient ordering.
- The tail quantile approximations are numerically sensitive. Coefficient changes, array length changes, or altered `t = -log2(ldexp(...))` transforms can silently degrade accuracy, especially in the extreme upper tail.
- The final fallback `2 / (pi * p)` is used for probabilities smaller than the last tabulated branch. Its behavior depends on `p` being positive and already validated by callers; direct internal misuse with zero or negative `p` would divide by zero or produce nonsensical values.
- `1 - p` in the quantile dispatcher can lose precision when `p` is very close to one. The branch is intended to route large probabilities to the opposite tail, but correctness depends on callers passing probabilities representable with enough complement precision or using the complement API where appropriate.
- The constructor calls validation helpers but does not branch on their return values before computing `location_bias`. This matches Boost.Math's policy style only if invalid-parameter policies throw or otherwise handle errors as expected; non-throwing policies may leave an object with invalid stored parameters.
- `static_assert(tag_type::value, ...)` rejects unknown precision and mantissas above 113 bits. This protects accuracy but means arbitrary multiprecision types may fail at compile time.
- Undefined statistic functions use `static_assert(assert_type::value == 0, ...)`. Depending on policy configuration, attempting to instantiate these APIs may be a compile-time error rather than a runtime policy error.
- `range` and `support` report the whole real line, but the comment in `support` says "outside it, the pdf is zero"; for a Landau distribution the support is all real numbers, so the comment is generic distribution wording rather than a finite-bound guarantee.
- The non-infinity branch of `support` returns `-tools::max_value<RealType>()` even after `using boost::math::tools::max_value;`. This is probably equivalent inside `boost::math`, but it is a visible qualification inconsistency with `range`.

## Unresolved Cross-Chunk References

- Lines before 4151 are required to identify the enclosing function start, the previous upper-tail approximation branches, and the beginning of the `ilogb(p) >= -64` branch that this chunk finishes.
- Earlier chunks define the lower-tail quantile approximations used by `landau_quantile_imp_prec`; this chunk only dispatches to them.
- Earlier chunks define `landau_pdf_imp` and `landau_cdf_imp`, which are the actual implementations behind public `pdf` and `cdf` wrappers in this chunk.
- Header includes, platform-conditionals, namespace openings, copyright notices, and the opening include guard are outside this chunk.
- Tests or call sites that verify the hard-coded constants for mode, median, entropy, and quantile accuracy are not visible in this chunk.
- No later source lines remain after this chunk; the file closes at line 4642.
