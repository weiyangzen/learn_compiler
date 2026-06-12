# Chunk Research: chunk_fb30d9797c20_0002

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/sinh_sinh_detail.hpp`
Line range: 472-1353

## Scope

This chunk covers the end of the host-side `__float128` initializer for `sinh_sinh_detail<Real, Policy>`, then closes the non-NVRTC host implementation and defines the CUDA-only implementation guarded by `BOOST_MATH_ENABLE_CUDA`.

Most of the visible CUDA block is precomputed sinh-sinh quadrature data in device constant memory. It provides eight refinement rows of abscissas and weights for `float` and `double`, pointer tables selecting those rows, row-size tables, `coefficients_selector` specializations, and the device entry point `sinh_sinh_integrate_impl()`.

## APIs And Entry Points

- The host-side tail of `sinh_sinh_detail<Real, Policy>::init(std::integral_constant<int, 4>)` finalizes the `BOOST_HAS_FLOAT128` coefficient vectors, updates committed refinements, sets `m_t_max`, and either grows `m_abscissas`/`m_weights` to `m_max_refinements + 1` or clamps `m_max_refinements` to the precomputed table count.
- Under `BOOST_MATH_ENABLE_CUDA`, the chunk includes CUDA-compatible Boost.Math headers for integer types, precision helpers, type traits, constants, fp classification, and policy error handling.
- CUDA constant-memory tables are declared for `float` abscissas and weights: `m_abscissas_float_1` through `_8`, `m_weights_float_1` through `_8`, plus pointer arrays `m_abscissas_float` and `m_weights_float`.
- CUDA constant-memory tables are declared for `double` abscissas and weights: `m_abscissas_double_1` through `_8`, `m_weights_double_1` through `_8`, plus pointer arrays `m_abscissas_double` and `m_weights_double`.
- `float_coefficients_size` and `double_coefficients_size` publish row lengths for the CUDA integration loop.
- `coefficients_selector<float>` and `coefficients_selector<double>` are device-side selector specializations that return the matching abscissa pointer table, weight pointer table, and size table.
- `sinh_sinh_integrate_impl<F, Real, Policy>()` is the device integration implementation. It accepts a callable `f`, a relative `tolerance`, optional output pointers for `error`, `L1`, and `levels`, and returns the callable result type `K = decltype(f(Real(0)))`.

## Control Flow

The chunk begins by completing the float128 host initializer. After the precomputed vector literals end, the initializer records all preloaded rows as committed. In threaded non-atomic-disabled builds it casts the row count through `boost::math::detail::atomic_unsigned_integer_type`; otherwise it assigns the unsigned member directly. It sets a fixed `m_t_max` value and reconciles requested maximum refinements with the number of precomputed rows.

The CUDA section is independent of the host vector implementation. It starts a fresh `boost::math::quadrature::detail` namespace after the `BOOST_MATH_HAS_NVRTC` guard closes. The coefficient data is not generated at runtime on device; it is compiled into `__constant__` arrays. Pointer tables then map refinement row index to the row arrays, and size tables supply row lengths because raw C arrays decay behind the pointer tables.

`sinh_sinh_integrate_impl()` mirrors the earlier host integration algorithm in device form:

- It imports standard math names through `BOOST_MATH_STD_USING`, constants `half` and `half_pi`, and Boost's `size_t`.
- It names the policy error context as `boost::math::quadrature::sinh_sinh<%1%>::integrate`.
- It deduces `K` from `f(Real(0))` and rejects integral return types with a static assertion.
- It probes `f(max_value<Real>())` and `f(-max_value<Real>())`; if either magnitude is greater than machine epsilon, it raises a domain error because sinh-sinh integration over the whole real line expects the integrand to decay to zero at both infinities.
- It selects constant-memory coefficient tables using `coefficients_selector<Real>`, which only has visible specializations for `float` and `double`.
- It builds the first estimate `I0` from the origin contribution `f(0) * half_pi<Real>()` plus row 0 symmetric samples `f(x) + f(-x)`. It accumulates `L1_I0` from absolute weighted sample magnitudes.
- It builds the second estimate `I1` from `I0` plus row 1 samples, then halves both `I1` and `L1_I1`, and computes the first error estimate `abs(I0 - I1)`.
- It iterates refinement levels starting at `i = 2`, replacing the previous estimate with half of itself plus new odd-grid samples scaled by `h = 1 / (1 << i)`.
- Inside each row loop, it samples positive and negative abscissas, accumulates the weighted symmetric contribution in `sum`, and accumulates an absolute contribution in `absum`.
- The row loop can stop early once `x > 100` and two consecutive weighted absolute terms fall below `epsilon<Real>() * L1_I1`, avoiding termination on a single zero of `f`.
- After each row, it updates `I1`, `L1_I1`, and `err`, raises an evaluation error if `L1_I1` is not finite, and exits when `err <= tolerance * L1_I1`.
- On exit it writes optional outputs and returns `I1`.

## State And Data Effects

- The host initializer mutates `m_committed_refinements`, `m_t_max`, `m_abscissas`, `m_weights`, and `m_max_refinements` for the `BOOST_HAS_FLOAT128` specialization path.
- CUDA coefficient arrays are immutable device constant memory from the perspective of callers. They are global namespace-scope definitions inside `boost::math::quadrature::detail`.
- The pointer tables store device pointers to row arrays. The integration function reads them only; it does not update global device state.
- `sinh_sinh_integrate_impl()` has no persistent internal state. It mutates only local accumulators and the optional output pointers `error`, `L1`, and `levels`.
- The callable `f` may have side effects. The implementation calls it at extreme finite values first, then at zero, then repeatedly at symmetric positive and negative abscissas. The visible code assumes repeated calls are valid and does not cache values across invocations.
- The output `levels` receives the final loop index `i`. If convergence occurs, this is the refinement level that satisfied the tolerance; if the loop runs through the limit, it can reflect the post-loop value.

## Dependencies

- The chunk depends on preprocessor configuration:
  - `BOOST_MATH_HAS_NVRTC` excludes the host implementation above this chunk.
  - `BOOST_HAS_FLOAT128` controls whether the float128 initializer tail is compiled.
  - `BOOST_MATH_ENABLE_CUDA` controls the entire CUDA block.
- Host float128 finalization depends on the class members and runtime extension machinery declared earlier in the same file: `m_abscissas`, `m_weights`, `m_max_refinements`, `m_committed_refinements`, and `m_t_max`.
- CUDA code depends on NVCC-style `__constant__` and `__device__` qualifiers and therefore is not ordinary host C++.
- `sinh_sinh_integrate_impl()` depends on Boost.Math constants, tools, fp classification, and policy error handling: `half`, `half_pi`, `boost::math::tools::max_value`, `boost::math::tools::epsilon`, `boost::math::isfinite`, `policies::raise_domain_error`, and `policies::raise_evaluation_error`.
- Return-type validation depends on `boost::math::is_integral<K>`, not `std::is_integral`, in the CUDA path.
- The algorithm depends on unqualified `abs` resolving correctly for `Real`, `K`, and possible complex return types after `BOOST_MATH_STD_USING`.
- The CUDA integration template depends on `coefficients_selector<Real>` being specialized. In this chunk, only `Real = float` and `Real = double` are supported.

## Risks And Invariants

- The CUDA constant arrays and row-size arrays must remain exactly synchronized. If a size entry exceeds its row array length, the device integration loop reads out of bounds; if it is too small, the quadrature omits samples.
- The pointer tables have eight entries indexed as rows 0 through 7. The visible refinement loop uses `for (; i <= 8U; ++i)` and then indexes `m_abscissas[i]`, `m_weights[i]`, and `m_size[i]`. Because the tables are length 8, index 8 would be out of bounds if the loop reaches that iteration. The host implementation earlier loops to `m_max_refinements` and uses vector-backed rows; the CUDA fixed-table bound appears to require cross-checking against intended 0-based row indexing.
- The initial two rows are treated specially before the refinement loop. Correctness relies on row 0 and row 1 being compatible with the halving relationship used to form nested estimates.
- The integration routine assumes the integrand decays to zero at both infinities and enforces that by evaluating at `+max_value<Real>()` and `-max_value<Real>()`. This can be unsafe for callables that overflow, branch poorly, or are undefined at such extreme finite inputs even if the mathematical limit is zero.
- The second domain-error path for negative infinity reports `y_max` in the formatted value rather than `y_min`, so diagnostics may show the wrong endpoint value.
- The singularity check only tests finiteness of `L1_I1`, not `I1` directly. A nonfinite signed or complex estimate with a finite accumulated `L1` would not be caught by that exact guard.
- `K sum = 0` assumes `K` is constructible/assignable from integer zero. This matches ordinary floating and complex types but is an implicit requirement for custom numeric return types.
- The early termination threshold `x > 100` and two-small-terms rule are hard-coded. It relies on the coefficient ordering and decay behavior of transformed sinh-sinh samples.
- Error reporting and optional output writes happen on device. Correct behavior depends on Boost policy/error handling being device-compatible for the compilation mode and on callers passing device-accessible output pointers.
- The CUDA block defines non-`static` namespace-scope `__constant__` variables in a header. Multiple CUDA translation units including this header may need toolchain/linkage behavior to tolerate these definitions.

## Unresolved Cross-Chunk References

- The beginning of `sinh_sinh_detail<Real, Policy>` and the main host `integrate()` algorithm are outside this chunk. They explain class construction, refinement extension, and the non-CUDA behavior that the device implementation mirrors.
- The bulk of the `BOOST_HAS_FLOAT128` initializer starts before line 472. This chunk only sees its final state reconciliation, not the full table layout or the initializer entry point.
- The public CUDA-facing wrapper that calls `detail::sinh_sinh_integrate_impl()` is not visible in this chunk. Call-site constraints, kernel launch context, and whether `Real` can be anything other than `float`/`double` are unresolved here.
- The generation source or validation method for the precomputed coefficient tables is not visible. This chunk cannot prove the constants match the host-generated sinh-sinh formula.
- Boost policy behavior on CUDA device code is external. Whether domain/evaluation errors return sentinel values, throw, trap, or otherwise signal depends on policy configuration and CUDA support code outside this range.
- The intended maximum CUDA refinement level needs confirmation from adjacent public API or tests because the visible table count and loop upper bound appear inconsistent.
