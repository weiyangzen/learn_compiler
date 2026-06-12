# Chunk Research: chunk_a75f898a90d3_0001

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp`  
Line range: 1-473

## Scope

This chunk is the opening host-side implementation of Boost.Math's exp-sinh quadrature detail class for integration over `(0, infinity)`. It covers the include guard, non-NVRTC host branch, standard/Boost dependencies, namespace opening, the `exp_sinh_detail<Real, Policy>` class declaration, lazy refinement-table generation, the constructor, the full `integrate` algorithm, generic coefficient generation for non-precomputed `Real` types, complete precomputed float and double initializers, and the beginning of the precomputed long-double initializer.

The range ends in the middle of `init(std::integral_constant<int, 3>)`, inside the long-double `m_weights` table. The rest of that initializer, optional `float128` initializer, namespace closure, and NVRTC/CUDA-specific implementation are outside this chunk.

## APIs And Entry Points

- `template<class Real, class Policy> class exp_sinh_detail`: private implementation class in `boost::math::quadrature::detail` for exp-sinh quadrature.
- `exp_sinh_detail(size_t max_refinements)`: allocates `m_abscissas` and `m_weights` vectors with the requested refinement capacity, stores `m_max_refinements`, then dispatches to the compile-time selected initializer.
- `template<class F> integrate(const F& f, Real* error, Real* L1, const char* function, Real tolerance, std::size_t* levels) const`: evaluates the quadrature for callable `f`. The return type `K` is deduced from `f(Real)`, allowing complex-valued integrands as long as `abs(K)` works.
- Private row accessors `get_abscissa_row(n)` and `get_weight_row(n)` lazily call `extend_refinements()` if row `n` is not yet committed, assert that the requested row is available, and return `m_abscissas[n]` or `m_weights[n]`.
- Private initializer overloads are declared for selector values `0`, `1`, `2`, `3`, and conditionally `4` under `BOOST_HAS_FLOAT128`.
- `extend_refinements() const` is the on-demand table builder for rows beyond the precomputed/generic committed rows.

## Initializer Selection

- `initializer_selector` chooses a coefficient source at compile time from `std::numeric_limits<Real>`.
- Selector `0` is used for non-specialized `numeric_limits`, non-binary radix types, or types outside the precomputed precision/exponent ranges; it computes rows at runtime.
- Selector `1` targets float-like binary types with fewer than 30 digits and max exponent at most 128.
- Selector `2` targets double-like types within `double` precision and exponent limits.
- Selector `3` targets long-double-like types within `long double` precision and exponent limit 16384.
- Selector `4` is declared only when `BOOST_HAS_FLOAT128` is enabled and targets 113-bit binary floating types with max exponent at most 16384.

## Control Flow

1. Lines 7-24 open the header guard and include the host implementation only when `BOOST_MATH_HAS_NVRTC` is not defined. Threaded builds include `<mutex>`.
2. Lines 30-142 declare `exp_sinh_detail`, including table state, refinement counters, the optional atomic/mutex synchronization path, and the helper APIs for row access and initialization.
3. Lines 54-78 implement row access. In threaded atomic builds the committed-refinement counter is loaded atomically; otherwise it is read directly. If the requested row is not available, `extend_refinements()` tries to append the next row.
4. Lines 88-129 implement `extend_refinements()`. It optionally locks `m_mutex`, exits if the maximum refinement count is already committed, increments `m_committed_refinements`, computes step size `h = 2^-row`, derives `t_max` from `m_t_min + m_abscissas[0].size() - 1`, then fills the new odd-index refinement nodes with `x = exp(pi/2 * sinh(t))` and weights `cosh(t) * pi/2 * x`.
5. Lines 144-150 construct the object and dispatch to the selected `init` overload.
6. Lines 153-292 implement integration. The algorithm builds two initial estimates from rows 0 and 1, tracks left/right abscissa cutoffs where additional terms no longer change the accumulated sum, halves the previous estimate at each refinement, adds the newly introduced row terms scaled by `h`, checks finite `L1`, and stops when `abs(I0 - I1) <= tolerance * L1_I1` or the table rows are exhausted.
7. Lines 295-371 implement selector `0`. It computes `m_t_min` from the logarithmic average of `min` and `epsilon`, computes `t_max` from `sqrt(max)`, generates rows 0 through 4 at runtime, and leaves commented debug-print code for regenerating coefficient tables.
8. Lines 373-411 implement selector `1` with precomputed `float` abscissa and weight tables, set `m_t_min = -4.18750000f`, update `m_committed_refinements`, and either resize vectors for additional lazy rows or clamp `m_max_refinements` to the table size.
9. Lines 413-451 implement selector `2` with precomputed `double` tables and the same post-initialization pattern, using `m_t_min = -6.164062500000000000`.
10. Lines 452-473 begin selector `3` under `#if LDBL_MAX_EXP == 16384`. This chunk includes the full long-double `m_abscissas` assignment and only the first seven rows of the long-double `m_weights` assignment.

## State And Data Flow

- `m_abscissas` and `m_weights` hold per-refinement vectors of transformed quadrature nodes and derivative weights. Rows 0 and 1 are required immediately by `integrate`; higher rows may be precomputed or lazily generated.
- `m_max_refinements` bounds table growth. Precomputed initializers resize the row vectors to `m_max_refinements + 1` when more rows are requested than bundled tables provide, otherwise they clamp `m_max_refinements` to the last bundled row.
- `m_committed_refinements` records the highest initialized row. It is atomic plus mutex-protected in threaded builds without `BOOST_MATH_NO_ATOMIC_INT`, and a mutable unsigned otherwise.
- `m_t_min` seeds both precomputed and lazy row generation. Runtime selector `0` derives it from floating-point limits; precomputed selector `1` and `2` assign fixed constants; selector `3` assigns it after this chunk.
- `integrate` accumulates `I0`, `I1`, `L1_I0`, `L1_I1`, `err`, `min_abscissa`, `max_abscissa`, and `first_j`. These values prune future rows and drive convergence/error reporting.
- Optional output pointers receive the final error estimate (`error`), L1 norm estimate (`L1`), and refinement level reached (`levels`) when non-null.

## Dependencies

- Standard library: `<cmath>`, `<vector>`, `<typeinfo>`, `std::numeric_limits`, `std::integral_constant`, `std::declval`, and optionally `std::mutex`/`std::lock_guard`.
- Boost.Math constants and tools: `boost::math::constants::{half, half_pi, two_div_pi}`, `boost::math::tools::{max_value, epsilon, log_min_value}`, `boost::math::lltrunc`, `boost::math::isfinite`, `BOOST_MATH_ASSERT`, and `boost::math::detail::atomic_unsigned_type`.
- Boost.Math policy error machinery is referenced through `policies::raise_evaluation_error`; a domain-error check for non-decaying integrands is present but commented out.
- Configuration macros control compilation and behavior: `BOOST_MATH_HAS_NVRTC`, `BOOST_MATH_HAS_THREADS`, `BOOST_MATH_NO_ATOMIC_INT`, `BOOST_HAS_FLOAT128`, and `LDBL_MAX_EXP`.
- The formulas depend on ADL-friendly overloads of `exp`, `log`, `sqrt`, `sinh`, `cosh`, `asinh`, `ceil`, `ldexp`, and `abs` for `Real`/`K`.

## Risks And Edge Cases

- The constructor initializes vectors with `max_refinements` rows, while generic `init(0)` writes rows `0..4` unconditionally. Correct callers must provide enough row capacity for the selected initializer, or construction can index past the vectors.
- `integrate` assumes rows 0 and 1 exist and that row vectors are non-empty. Very small refinement counts or failed initialization would make the first two estimates invalid.
- The loop `while (abscissas_row[j] < min_abscissa) ++j;` has no explicit `j < size` guard. It relies on sorted rows and a valid `min_abscissa` found from prior rows.
- The refinement step calculation `static_cast<Real>(1 << i)` uses an integer shift before conversion. Excessively high `i` can overflow or become undefined before reaching `Real`.
- `auto abscissas_row = get_abscissa_row(i)` and `auto weight_row = get_weight_row(i)` copy whole vectors rather than binding references. This avoids some concurrent mutation hazards after retrieval but can be costly for large generated rows.
- `extend_refinements()` computes only one additional row per call. The accessor asserts immediately after one extension, so access patterns must request rows sequentially or start from an already committed row near `n`.
- Non-atomic builds mutate `m_abscissas`, `m_weights`, and `m_committed_refinements` from `const` methods without synchronization. Concurrent integration on the same object is only guarded in the atomic/threaded configuration path.
- The convergence test uses `err <= tolerance * L1_I1`; if the integrand is exactly or numerically zero across sampled nodes, convergence can occur with low information after the extra zero-integral retry logic.
- `L1_I1` non-finiteness is checked only inside the refinement loop, not during the two initial row sweeps. Singular values encountered before level 2 can propagate differently.
- The long-double initializer is gated by `LDBL_MAX_EXP == 16384`; platforms with different long-double exponent ranges need the later fallback/preprocessor path outside this chunk.

## Unresolved Cross-Chunk References

- The `init(std::integral_constant<int, 3>)` body continues in the next chunk: the final long-double weight row, committed-refinement update, `m_t_min`, resize/clamp logic, and closing brace are not visible here.
- The optional `init(std::integral_constant<int, 4>)` for `BOOST_HAS_FLOAT128` is declared in this chunk but defined after this range.
- The namespace closure, outer `#else` for `BOOST_MATH_HAS_NVRTC`, CUDA/NVRTC coefficient arrays and device implementation, and final include-guard close are outside this chunk.
- Public wrappers that choose `max_refinements`, validate tolerances, or call `exp_sinh_detail::integrate` are not in this file slice, so caller-side invariants cannot be confirmed here.
- The commented domain-error check references behavior for non-decaying integrands but is disabled in this implementation; any active handling for that condition must come from callers or later code outside the chunk.
