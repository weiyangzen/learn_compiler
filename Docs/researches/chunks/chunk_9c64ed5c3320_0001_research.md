# Chunk Research: chunk_9c64ed5c3320_0001

Source: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/tanh_sinh_detail.hpp`
Line range: 1-824

## Scope

This chunk defines the front portion of Boost.Math's internal `boost::math::quadrature::detail::tanh_sinh_detail<Real, Policy>` implementation. It covers the include guard and dependencies, the class template declaration, precision-dependent table selection, row access and lazy refinement generation, abscissa/weight transform helpers, the complete adaptive `integrate` implementation for transformed integrands over `(-1, 1)`, the generic computed initializer, and most of the built-in table initializers for `float`, `double`, and `long double`. The chunk ends inside the optional `BOOST_HAS_FLOAT128` initializer's hard-coded abscissa table, so that initializer, the pruning implementation, and file closure are unresolved beyond this range.

The class is an implementation detail used by the public `tanh_sinh` quadrature wrapper. The integrand contract visible here is the two-argument form `f(x, xc)`, where `x` is the point and `xc` is a complement-like distance from an endpoint. The public one-argument API is adapted to this shape outside the chunk.

## Major APIs And Entry Points

- `tanh_sinh_detail<Real, Policy>`: internal quadrature engine parameterized on floating-point type and Boost.Math policy. It stores abscissa rows, weight rows, first-complement split points, maximum refinement settings, the current committed refinement count, and transform bounds.
- `initializer_selector`: compile-time dispatch key that selects initialization strategy by `std::numeric_limits<Real>`. Non-specialized or non-binary types use computed initialization (`0`); binary types roughly matching `float`, `double`, `long double`, and optionally IEEE quad use precomputed tables (`1` through `4`).
- Constructor `tanh_sinh_detail(size_t max_refinements, const Real& min_complement)`: records the requested maximum refinement count and dispatches to `init(min_complement, integral_constant<...>)`.
- `integrate<F>`: the core public method of the detail object. It evaluates transformed quadrature nodes, adaptively refines rows, estimates error from successive estimates plus endpoint truncation, optionally writes `error`, `L1`, and `levels`, and returns the computed integral in the deduced result type.
- Row accessors `get_abscissa_row`, `get_weight_row`, and `get_first_complement_index`: ensure a requested row is committed, lazily extend tables when needed, then return the cached row or split index.
- `extend_refinements() const`: lazily computes the next row from `m_t_max`, `m_t_crossover`, and the tanh-sinh transform. Under threaded builds with atomics, it serializes extension with `m_mutex`.
- Transform helpers: `abscissa_at_t`, `weight_at_t`, `abscissa_complement_at_t`, and `t_from_abscissa_complement` implement the tanh-sinh coordinate transform, quadrature weight, numerically safer endpoint complement storage, and inverse complement-to-`t` bound estimate.
- `init(..., integral_constant<int, 0>)`: computed fallback initializer. It generates row zero plus committed rows through refinement level 4 from the transform formulas.
- `init(..., integral_constant<int, 1/2/3>)`: table-backed initializers for float-like, double-like, and long-double-like `Real`. They fill `m_abscissas`, `m_weights`, and `m_first_complements`, set `m_committed_refinements`, resize or clamp to `m_max_refinements`, set transform metadata, and call `prune_to_min_complement`.
- `init(..., integral_constant<int, 4>)`: optional float128 initializer guarded by `BOOST_HAS_FLOAT128`; it starts in this chunk but continues past line 824.
- `prune_to_min_complement`: declared and called by the table-backed initializers, but its definition is outside this chunk.

## Control Flow

### Construction And Table Selection

Construction dispatches entirely through `initializer_selector`. The selector first rejects unknown or non-binary `Real` types into the computed path, then compares `digits` and `max_exponent` against float, double, long double, and optional float128 thresholds. This means table-backed startup is reserved for known binary precision ranges, while arbitrary multiprecision or custom numeric types can still work through runtime formula generation.

The computed initializer commits four refinement rows up front. It derives `m_inital_row_length` from `ceil(t_from_abscissa_complement(min_complement))`, stores `m_t_max` as that length, uses the complement for `0.5` to decide where rows switch from direct abscissas to endpoint-complement storage, allocates row vectors through `m_max_refinements + 1`, fills row zero including `t = 0` and the final endpoint complement at `m_t_max`, then fills rows 1 through 4 with odd intermediate positions.

The table-backed initializers assign literal vectors for several rows. After assignment, each initializer records the committed row count as `m_abscissas.size() - 1`. If the user requested more refinements than the table contains, the vectors are resized so later rows can be generated lazily. If the user requested fewer refinements, `m_max_refinements` is clamped down to the table's last row. Each table-backed path then sets `m_t_max`, computes `m_t_crossover`, and delegates trimming to `prune_to_min_complement`.

### Lazy Refinement Generation

When `integrate` requests a row through `get_abscissa_row`, `get_weight_row`, or `get_first_complement_index`, the accessor compares the committed row count against the requested row. If the row is missing, `extend_refinements` advances the committed count and generates one new row. In threaded builds with atomic support, the extension is protected by `std::lock_guard<std::mutex>` and rechecks `m_committed_refinements` against `m_max_refinements` after locking.

`extend_refinements` sets `h = 2^-row`, reserves capacity based on `ceil((m_t_max - h) / (2*h))`, then iterates odd positions `h, 3h, 5h, ... < m_t_max`. For positions before `m_t_crossover`, it stores the direct abscissa `tanh(pi/2 * sinh(t))`. For positions near the endpoint, it stores the negative abscissa complement, using `-abscissa_complement_at_t(t)` so endpoint-adjacent points can be reconstructed without losing precision to `1 - tiny`.

### Initial Integral Estimate

`integrate` starts with the center point contribution `half_pi<Real>() * f(0, 1)` and an L1 accumulator from its absolute value. It then chooses the usable left and right endpoint positions in row zero. The `left_min_complement` and `right_min_complement` arguments prevent evaluating too close to endpoints where rounding inside the user function could collapse to the endpoint.

The first endpoint checks call `f(-1 - stored_complement, stored_complement)` on the left and `f(1 + stored_complement, -stored_complement)` on the right. If either endpoint sample is not finite, the code backs away from the endpoint until it finds a finite value or exhausts the row. It also backs away from contributions that are insignificant relative to `L1_I0 * max(epsilon<Real>(), tolerance^2)`. If either side reaches position zero, it raises an evaluation error saying the function appears non-finite everywhere.

After endpoint setup, row zero is accumulated symmetrically. Stored positive values are direct abscissas; stored negative values are complements representing `x - 1`. The loop reconstructs `x` and `xc`, evaluates right and left samples only while their indexes remain inside the usable endpoint positions, and updates both the integral and L1 estimate.

### Adaptive Refinement Loop

The main refinement loop starts at `k = 1` and always runs until at least level 4 unless it hits a hard termination condition. Each level halves the previous integral and L1 estimates, halves `h`, obtains the next abscissa/weight row, and updates the logical endpoint positions. Because each row stores only odd-numbered refinement nodes, the old logical endpoint positions are doubled and converted to row indexes one position left of the new logical boundary, with a single adjacent-row check against the left or right minimum complement.

For each level, the code again probes the new extreme usable left and right endpoint samples. Non-finite samples force the corresponding boundary inward by two logical positions until finite. If the boundary is exhausted, `policies::raise_evaluation_error` is returned. It also records `truncate_left` and `truncate_right` flags when the endpoint contribution is below the tail tolerance, but those position decrements are delayed until after the level's contribution is computed.

The row loop then scans all generated odd nodes until both left and right endpoint indexes are out of range. It reconstructs direct abscissas or endpoint-complement points using `first_complement_index`, evaluates `f(x, -xc)` for the right half and `f(-x, xc)` for the left half when allowed, accumulates the weighted term into `sum`, and separately accumulates an absolute contribution into `absum`. After the row scan, `sum * h` is added to the integral and `absum * h` to the L1 estimate.

### Error, Thrashing, And Termination

The primary error estimate is `abs(I0 - I1)`, the difference between successive refinement estimates. A non-finite `I1` raises an evaluation error. Once past level 4, the loop tracks "thrashing" where the error does not improve enough (`err * 1.5 > last_err`). It may terminate early if the error has increased repeatedly, if the previous error is already small, if root-epsilon precision has likely been reached, or if endpoint contribution relative to the current sum suggests unreachable endpoint area. On this early termination path, it rolls the result back to `I0`, restores the previous L1, decrements the level count, and adds `endpoint_error` to the returned error.

Normal convergence requires `err <= abs(tolerance * L1_I1)` and `k >= 4`. Before accepting convergence, the code sanity-checks cases where endpoint boundaries were narrowed because of singular or non-finite samples. It compares adjacent weighted endpoint contributions; if the integral appears to be increasing toward the narrowed endpoint, it raises an evaluation error advising a two-argument functor. Otherwise it adds the endpoint truncation estimate and breaks.

At loop exit, the method writes optional `error`, `L1`, and `levels` outputs and returns `I1`.

## State And Data Structures

- `m_abscissas`: vector of refinement rows. Row zero includes the center and endpoint-like entries; later rows hold odd refinement nodes. Values before `first_complement` are direct abscissas in `[0, 1)`, while later values are negative endpoint complements.
- `m_weights`: vector of weight rows aligned with `m_abscissas`.
- `m_first_complements`: per-row index at which stored abscissas switch from direct positive abscissas to negative complements.
- `m_max_refinements`: maximum refinement level permitted. Table-backed initializers may reduce this if the requested level is below the table range; they may also resize storage to permit later lazy generation.
- `m_inital_row_length`: typo-preserved member name used as the base row length and `m_t_max` seed. It is `4` for float/double tables and `9` for long double/float128 tables in this chunk; computed initialization derives it from `min_complement`.
- `m_committed_refinements`: highest row already populated. It is atomic under threaded builds with atomic support and otherwise an unsigned integer.
- `m_mutex`: present only for threaded atomic builds and used to serialize lazy row extension.
- `m_t_max`: upper transform coordinate for row generation.
- `m_t_crossover`: transform coordinate corresponding to complement `0.5`; it drives the direct-abscissa versus complement-storage split.
- Local integration state includes endpoint logical positions and indexes, successive integral estimates `I0`/`I1`, L1 estimates, `h`, `err`, `endpoint_error`, and `thrash_count`.

## Dependencies

- Standard library: `<cmath>` supplies `tanh`, `sinh`, `cosh`, `exp`, `log`, `sqrt`, `ceil`, `ldexp`, `fabs`, and related math functions; `<vector>` stores row tables; `<typeinfo>` is included though not directly used in this chunk; `<mutex>` is conditionally included for thread-safe lazy extension.
- Numeric traits: `std::numeric_limits<Real>` controls initializer selection and assumes meaningful `digits`, `radix`, and `max_exponent`.
- Boost.Math constants: `half`, `half_pi`, `pi`, and related constants define the tanh-sinh transform and integration scaling.
- Boost.Math tools and config: `boost/math/tools/atomic.hpp`, `boost/math/tools/config.hpp`, `boost::math::tools::epsilon`, `root_epsilon`, `BOOST_MATH_ASSERT`, `BOOST_MATH_HAS_THREADS`, `BOOST_MATH_NO_ATOMIC_INT`, and `BOOST_HAS_FLOAT128` drive portability, assertions, and optional code paths.
- Boost.Math utilities visible by use: `boost::math::itrunc`, `boost::math::lltrunc`, `boost::math::isfinite`, and `boost::math::signbit` are required even though their defining headers may be included transitively elsewhere.
- Boost.Math policies: `policies::raise_evaluation_error` handles singular/non-finite integrands and endpoint failure diagnostics using the caller-supplied `function` name and `Policy`.
- Public wrapper dependency: calls from `boost/math/quadrature/tanh_sinh.hpp` adapt finite, infinite, and one-argument integrations into this detail API and provide `left_min_complement`/`right_min_complement`.

## Risks And Edge Cases

- The endpoint representation is subtle. Negative stored abscissas are not negative points; they are complements near `+1`, reconstructed differently for left and right evaluations. Misinterpreting these rows would cause endpoint precision loss or wrong signs.
- The integration loop assumes `left_min_complement` and `right_min_complement` are small enough that row-zero endpoint decrements stay within complement-stored entries. The code asserts this but does not provide a release-mode guard at that point.
- `m_abscissas[0].size() - 1` assumes initialization produced a non-empty row zero. This is true for the visible initializers but would be fragile for future initializer changes or unusual `min_complement` values.
- `extend_refinements` increments `m_committed_refinements` before filling the row. The threaded path protects this with a mutex during extension, but accessors call extension separately for abscissas, weights, and first-complement indexes. Correctness depends on the locked extension and on no reader observing partially filled rows through another accessor in an unsafe build configuration.
- The non-atomic non-threaded path mutates `mutable` row vectors from `const` methods without synchronization. Sharing a detail object across threads when `BOOST_MATH_HAS_THREADS` or atomic support is disabled would race during lazy extension.
- `endpoint_error / sum` in the thrashing heuristic can be problematic if `sum` is zero or near zero. Floating-point infinities may intentionally force termination, but this is a numerical edge case for cancellation-heavy integrands.
- The L1 estimate uses `Real`, while `result_type` may differ from `Real` if `f` returns a complex or custom scalar. The code relies on `abs(result_type)` being convertible to `Real` and on zero literals being assignable to `result_type`.
- The code uses `decltype(std::declval<F>()(...))` for the return type but takes `F f` by value. Heavy or move-only callables may behave differently than a by-reference API.
- The table literals are enormous and precision-specific. Edits to initializer tables, `m_first_complements`, or row ordering can silently break endpoint reconstruction and convergence.
- The `#pragma GCC system_header` suppresses diagnostics for later literal tables under GCC. That can hide literal overflow/range warnings in this header, especially in the long-double and float128 initializers.
- The optional float128 literals use `Q` suffixes and only compile under the corresponding Boost/platform configuration. Portability depends on the compiler accepting those literals when `BOOST_HAS_FLOAT128` is defined.
- `m_inital_row_length` is misspelled. It is internally consistent, but any external search or refactor expecting `initial` can miss it.

## Unresolved Cross-Chunk References

- The `BOOST_HAS_FLOAT128` initializer starts at line 801 and is incomplete at line 824. Its remaining abscissa rows, weights, first-complement table, committed refinement setup, resizing/clamping, transform metadata, and pruning call must be read after this chunk.
- `prune_to_min_complement` is declared and called in this chunk but defined later. Its behavior is necessary to know how table-backed rows are trimmed for caller-selected `min_complement`.
- The file's namespace closures and include guard closure are beyond this range.
- The public `tanh_sinh` wrapper is outside this file chunk. It determines how user-facing intervals map to this `(-1, 1)` detail integrator, how one-argument functors are adapted, and what min-complement values are passed for finite and infinite transformations.
- The exact declarations or include origins for `policies::raise_evaluation_error`, `boost::math::itrunc`, `lltrunc`, `isfinite`, and `signbit` are not in this chunk. They are available through Boost.Math headers but not defined here.
- Any tests or callers that validate these hard-coded tables are outside this chunk. This chunk alone does not reveal how Boost.Math guards against regressions in table values or convergence heuristics.

## Research Notes

The key model for this chunk is a cached tanh-sinh engine over `(-1, 1)` that trades memory for fast repeated integrations. Rows are symmetric and store only nonnegative-side transform data; the integration loop evaluates both sides with carefully managed endpoint-complement arguments. The high-risk areas are endpoint narrowing, complement reconstruction, lazy row extension under conditional threading support, and the large precision-specific constant tables.
