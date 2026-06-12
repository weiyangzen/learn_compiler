# Chunk Research: chunk_e976c17eafb7_0001

Source: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/sinh_sinh_detail.hpp`
Line range: 1-471

## Scope

This chunk covers the start of Boost.Math's CPU-side `sinh_sinh_detail` quadrature implementation: include guards, non-NVRTC host includes, namespace setup, the `sinh_sinh_detail<Real, Policy>` class declaration, lazy refinement generation, the constructor, the main `integrate` algorithm, generic computed-table initialization, and the beginning of precision-specific precomputed coefficient initializers. The chunk ends inside the `BOOST_HAS_FLOAT128` `init(std::integral_constant<int, 4>)` weight table, so completion of that function and all following CUDA-device code are cross-chunk references.

## APIs And Entry Points

- `boost::math::quadrature::detail::sinh_sinh_detail<Real, Policy>` is the core host helper class for sinh-sinh quadrature over the full real line.
- `sinh_sinh_detail(size_t max_refinements)` allocates `m_abscissas` and `m_weights` with `max_refinements` rows and dispatches to a compile-time-selected `init` overload.
- `template<class F> integrate(const F f, Real tolerance, Real* error, Real* L1, std::size_t* levels) const` is the public integration entry point. It returns `decltype(f(Real{}))`, rejects integral return types with a `static_assert`, accepts optional output pointers for error estimate, L1 norm estimate, and used level count, and uses `Policy` for Boost.Math error handling.
- `get_abscissa_row(std::size_t n)` and `get_weight_row(std::size_t n)` are private accessors that lazily call `extend_refinements()` if a requested refinement row has not yet been committed.
- `extend_refinements() const` computes one additional row of sinh-sinh abscissas and weights from the analytic transform when the precomputed tables do not already cover the requested level.
- `init(std::integral_constant<int, N>)` overloads initialize abscissa/weight tables for different `Real` capabilities:
  - selector `0`: generic runtime table computation for non-specialized, non-binary, or otherwise unsupported precision traits.
  - selector `1`: float-like tables.
  - selector `2`: double-like tables.
  - selector `3`: long-double-like tables when `LDBL_MAX_EXP == 16384`.
  - selector `4`: `__float128`-like tables under `BOOST_HAS_FLOAT128`; only its beginning is in this chunk.

## Control Flow

- Preprocessor flow starts with the include guard and excludes all host implementation under `BOOST_MATH_HAS_NVRTC`. Thread support conditionally includes `<mutex>` and changes committed-refinement bookkeeping to atomic plus mutex.
- `initializer_selector` chooses the most suitable initializer from `std::numeric_limits<Real>`:
  - non-specialized or non-binary `Real` falls back to computed tables.
  - small binary float-like types select table set `1`.
  - types no wider than `double` select table set `2`.
  - types no wider than the platform long double with exponent up to 16384 select table set `3`.
  - when available, types no wider than 113-bit precision and exponent up to 16384 select float128 table set `4`.
- `get_abscissa_row` and `get_weight_row` first compare `m_committed_refinements` with the requested row. In threaded builds with atomics they use `.load()` and assert after extension; in non-atomic builds they compare the unsigned member directly.
- `extend_refinements()` locks `m_mutex` in threaded atomic builds, rechecks whether the maximum committed refinement has already been reached, increments `m_committed_refinements`, and fills `m_abscissas[row]` and `m_weights[row]` for odd sample positions at spacing `2*h`.
- `integrate` begins by evaluating `f(max_value<Real>())` and `f(-max_value<Real>())`; if either endpoint is not approximately zero according to `epsilon<Real>()`, it raises a domain error.
- The first quadrature estimate `I0` includes the special central value `f(0) * half_pi<Real>()` plus symmetric evaluations at row 0 abscissas.
- The second estimate `I1` starts from `I0`, adds row 1 symmetric evaluations, then halves the estimate and L1 norm to account for the refined step.
- Further refinement iterates from level 2 through `m_max_refinements`. Each iteration:
  - promotes the previous estimate to `I0`;
  - initializes `I1` and `L1_I1` as half the previous values;
  - computes `h = 1 / (1 << i)`;
  - obtains the current abscissa/weight rows, lazily extending them if needed;
  - evaluates `f(x)` and `f(-x)` for each positive abscissa;
  - accumulates weighted sums and absolute sums;
  - stops scanning a row early after two consecutive small weighted absolute terms beyond `x > 100`;
  - adds `sum*h` and `absum*h`, estimates `err = abs(I0 - I1)`, checks for non-finite L1 state, and stops when `err <= tolerance * L1_I1`.
- `init(0)` computes rows 0 through 4 at runtime using the same sinh-sinh transform. Row 0 advances by `h`; later rows advance by `2*h` because they represent newly introduced points between coarser refinements.
- `init(1)`, `init(2)`, and `init(3)` assign static nested initializer lists for abscissas and weights, set committed refinement to `m_weights.size() - 1`, set a precision-specific `m_t_max`, and then either resize vectors up to `m_max_refinements + 1` or clamp `m_max_refinements` to the highest precomputed row.
- `init(4)` begins under `BOOST_HAS_FLOAT128` at line 449. This chunk includes its abscissa table and the start of its weight table but not its closing bookkeeping.

## State And Data Model

- `m_t_max` bounds transform-space sampling. It controls how many positive abscissas each row contains and is tuned per precision path.
- `m_abscissas` stores only positive abscissas for each refinement row. The central abscissa `0` is deliberately excluded and handled directly in `integrate`.
- `m_weights` stores the corresponding positive weights for each row. `integrate` relies on `m_abscissas[row].size()` matching `m_weights[row].size()`.
- `m_max_refinements` is initialized from the constructor argument and may be clamped down by precomputed initializers if the requested maximum is below or above table coverage. The constructor initially sizes vectors to `max_refinements`, while the initializers later assign or resize them.
- `m_committed_refinements` records the highest available row. It is mutable because `integrate` is `const` but may lazily extend the tables. In threaded atomic builds it is a Boost atomic unsigned type protected by `m_mutex` during extension; otherwise it is a mutable unsigned.
- The return type `K` is the exact type returned by `f(Real)`, allowing real or complex floating-point output. The convergence metric and L1 norm use `Real` magnitudes obtained via `abs(K)`.
- Error outputs are optional raw pointers. They are written only after the loop completes, so domain/evaluation errors return before output pointer assignment.

## Dependencies

- Standard headers used in this chunk include `<cmath>`, `<string>`, `<vector>`, `<typeinfo>`, and conditionally `<mutex>`.
- Boost dependencies include:
  - `boost/math/tools/config.hpp` for platform/config macros such as `BOOST_MATH_HAS_NVRTC`, `BOOST_MATH_HAS_THREADS`, `BOOST_HAS_FLOAT128`, and CUDA-related configuration outside this chunk.
  - `boost/math/constants/constants.hpp` for `half`, `half_pi`, and `two_div_pi`.
  - `boost/math/tools/atomic.hpp` for `boost::math::detail::atomic_unsigned_type` and `atomic_unsigned_integer_type`.
  - `boost/math/policies/error_handling.hpp` for `raise_domain_error` and `raise_evaluation_error`.
  - `boost/math/special_functions/trunc.hpp` for `boost::math::lltrunc`.
  - Boost.Math tools referenced through included/configured headers: `max_value<Real>()`, `epsilon<Real>()`, and `isfinite`.
- Numeric functions are intentionally imported with local `using std::...` declarations to support overloads for extended precision types: `abs`, `sqrt`, `ldexp`, `ceil`, `sinh`, `cosh`, `exp`, and `log`.
- The long-double table initializer is conditioned on `LDBL_MAX_EXP == 16384`, which depends on `<cfloat>` or platform definitions included transitively by Boost configuration.

## Risks And Edge Cases

- Constructor sizing uses `m_abscissas(max_refinements)` but later code indexes rows up to `m_max_refinements` inclusive. Precomputed paths resize to `m_max_refinements + 1` when needed, while the generic `init(0)` immediately writes rows `0..4`; a caller-provided `max_refinements` below 5 would be unsafe in the generic path unless outer callers enforce a minimum.
- `extend_refinements()` increments `m_committed_refinements` before filling the row. In threaded builds this occurs under the mutex, and accessors assert after the call, but the atomic publication happens before vector contents are fully populated. Correctness depends on the mutex/recheck protocol and on other threads not observing the increment and reading the row concurrently while it is still being filled.
- `auto abscissa_row = get_abscissa_row(i)` and `auto weight_row = get_weight_row(i)` copy whole vectors rather than binding references. This avoids some concurrent mutation hazards but can add heavy allocation/copy cost for high refinement levels.
- `Real h = static_cast<Real>(1) / static_cast<Real>(1 << i)` shifts an `int`. Very large `i` values can overflow or produce undefined behavior if `m_max_refinements` can exceed the bit width of `int`.
- Domain checks call the user function at `+/-tools::max_value<Real>()`. Functions that overflow, throw, or are undefined at such extreme values may fail before quadrature begins even if the integral is otherwise meaningful.
- The negative-infinity domain error formats `y_max` rather than `y_min` in the message at lines 177-178. That appears to be a diagnostic bug visible in this chunk.
- The convergence test uses absolute difference between successive estimates normalized by the L1 estimate. Highly oscillatory or cancellation-heavy integrands may produce a misleading small `err` even when pointwise values are large.
- Singularities inside the real domain are detected only indirectly when `L1_I1` becomes non-finite. Finite but very large spikes may not trigger the evaluation error.
- Precomputed table literals are huge and precision-specific. Any transcription mismatch between `m_abscissas` and `m_weights` row sizes would surface only at runtime through out-of-range access or inaccurate integration; this chunk does not contain explicit row-size validation.
- The chunk ends in the middle of `init(4)`, so local reasoning cannot confirm the float128 initializer's committed-refinement count, `m_t_max`, resize/clamp behavior, or closing preprocessor structure.

## Unresolved Cross-Chunk References

- The remainder of `init(std::integral_constant<int, 4>)` after line 471 must define the rest of the float128 weights, assign `m_committed_refinements`, set `m_t_max`, and perform the same resize/clamp logic if it follows the earlier initializers.
- The closing of `BOOST_HAS_FLOAT128`, `BOOST_MATH_HAS_NVRTC`, namespaces, and the header guard are outside this chunk.
- CUDA/device-side support starts later in the file under `BOOST_MATH_ENABLE_CUDA`; this chunk only covers the host class and cannot confirm how device coefficient selectors mirror the host tables.
- The public wrapper that constructs `sinh_sinh_detail` and supplies `max_refinements`, `tolerance`, `Policy`, and defaults is outside this chunk. That wrapper likely enforces valid refinement counts and exposes this helper to users.
- Tests or documentation for supported integrand behavior, minimum refinements, thread-safety expectations, and endpoint-decay requirements are outside this chunk.
