# Chunk Research: chunk_c94ce545409d_0003

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/exp_sinh_detail.hpp`
Line range: 516-2002

## Scope

This chunk is the final segment of Boost.Math's `exp_sinh_detail.hpp`. It starts at the tail of the host-side `BOOST_HAS_FLOAT128` initializer, then closes the non-NVRTC host implementation block. The rest of the range is the CUDA-specific implementation enabled by `BOOST_MATH_ENABLE_CUDA`.

The CUDA portion contains no dynamically generated refinement tables. Instead, it defines fixed `__constant__` device-memory coefficient tables for exp-sinh quadrature in `float` and `double`, plus a device-only integration routine that uses those tables. The file ends in this chunk with the closing namespace braces and include-guard `#endif`.

## APIs And Data Defined

### Host float128 initializer tail

Lines 516-541 finish `exp_sinh_detail<Real, Policy>::init(const std::integral_constant<int, 4>&)`, guarded by `BOOST_HAS_FLOAT128` and by the enclosing non-NVRTC block. The visible portion:

- Sets `m_committed_refinements` to `m_weights.size() - 1`, using `boost::math::detail::atomic_unsigned_integer_type` when both atomics and Boost.Math thread support are available.
- Sets `m_t_min` to the float128 literal `-8.916559006047578828258918121202852111589Q`.
- Resizes `m_abscissas` and `m_weights` up to `m_max_refinements + 1` if the caller requested more rows than the precomputed float128 initializer supplied.
- Otherwise clamps `m_max_refinements` to `m_abscissas.size() - 1`.
- Leaves a commented-out diagnostic block for printing `m_t_min`, abscissas, and weights.

This is a continuation from earlier lines; the actual float128 `m_abscissas` and `m_weights` table literals begin before this chunk.

### CUDA coefficient tables

Lines 551-2000 are enabled only when `BOOST_MATH_ENABLE_CUDA` is defined. They include Boost.Math headers needed by the device implementation and reopen `boost::math::quadrature::detail`.

The CUDA data API is a set of device constant arrays:

- `m_abscissas_float_1` through `m_abscissas_float_8` store eight precomputed `float` abscissa rows. Their row sizes are 9, 8, 16, 33, 66, 132, 263, and 527.
- `m_weights_float_1` through `m_weights_float_8` store matching `float` weights.
- `m_abscissas_float[8]` and `m_weights_float[8]` are pointer tables that index the eight row arrays.
- `m_abscissas_double_1` through `m_abscissas_double_8` store eight precomputed `double` abscissa rows. Their row sizes are 13, 12, 25, 49, 98, 196, 393, and 786.
- `m_weights_double_1` through `m_weights_double_8` store matching `double` weights.
- `m_abscissas_double[8]` and `m_weights_double[8]` are pointer tables for the double rows.
- `float_coefficients_size[8]` and `double_coefficients_size[8]` record the row lengths and are used as bounds by the device integration loop.

The comment at lines 564-565 explains the storage shape: CUDA uses separate fixed-size arrays plus pointer tables because a dense two-dimensional array would waste too much memory.

### Type-to-coefficients selector

Lines 1829-1846 declare and specialize `coefficients_selector<T>` for the CUDA path:

- `coefficients_selector<float>` exposes `abscissas()`, `weights()`, and `size()` device functions returning the float pointer table, weight pointer table, and size table.
- `coefficients_selector<double>` does the same for double.

There is only a forward declaration for the primary template. No CUDA selector is provided here for `long double`, `__float128`, arbitrary precision types, or complex-valued real domains. The result type of the integrand may still be non-`Real`, but the quadrature abscissa type must be exactly `float` or `double` in this CUDA implementation.

### CUDA integration routine

Lines 1849-1993 define:

```cpp
template <typename F, typename Real, typename Policy = policies::policy<> >
__device__ auto exp_sinh_integrate_impl(
    const F& f,
    Real tolerance,
    Real* error,
    Real* L1,
    boost::math::size_t* levels)
```

The return type is deduced as `K = decltype(f(static_cast<Real>(0)))`, so the integrand can return a scalar or another type supporting the arithmetic used in the routine. The routine computes an exp-sinh quadrature estimate over `(0, infinity)` using the precomputed CUDA tables. It optionally writes the absolute error estimate, L1 norm estimate, and final refinement level through nullable output pointers.

The device implementation is structurally similar to the host `exp_sinh_detail<Real, Policy>::integrate` implementation earlier in the file, but it is table-limited to eight precomputed refinement levels and does not lazily extend refinements.

## Control Flow

The host-side visible control flow is only initializer finalization:

1. Store the committed refinement count according to the thread/atomic configuration.
2. Store the float128 `m_t_min`.
3. Either resize coefficient vectors to the requested max-refinement capacity or clamp `m_max_refinements` to the amount of precomputed data.
4. Close the non-NVRTC namespaces and guard.

The CUDA integration flow is more substantial:

1. Select the coefficient tables for `Real` through `coefficients_selector<Real>`.
2. Initialize the abscissa window as `[0, max_value<Real>]`, the first estimate `I0 = 0`, and the first L1 estimate `L1_I0 = 0`.
3. Iterate row 0. For each abscissa, evaluate `f(x)`, accumulate `I0 += y * weight`, and accumulate `L1_I0 += abs(y) * weight`. If adding a term no longer changes a nonzero sum, set `max_abscissa` to the current abscissa and stop scanning the row.
4. Initialize `I1` from `I0`, then scan row 1 up to `max_abscissa`. This builds a second estimate while also tracking the left-side cutoff:
   - If leading terms do not change the sum, update `min_abscissa` and `first_j`.
   - Once a term does change the sum, mark `have_first_j` so later skipped leading terms are not reconsidered.
5. If `I0` is still zero after row 0, reset the abscissa window to the full domain so the next level can determine whether the integral is truly zero or the sampled range simply missed the contribution.
6. Halve `I1` and `L1_I1`, then compute `err = abs(I0 - I1)`.
7. For refinement levels `i = 2` through `7`:
   - Promote the previous `I1` and `L1_I1` to `I0` and `L1_I0`.
   - Start the new estimate from half the previous estimate.
   - Compute `h = 1 / (1 << i)`.
   - Choose the current coefficient row and approximate the starting index from the previous `first_j` with `first_j == 0 ? 0 : 2 * first_j - 1`.
   - Advance `j` until the row reaches `min_abscissa`.
   - Accumulate new row samples while `j < m_size[i]` and `abscissas_row[j] < max_abscissa`.
   - Add the weighted row contribution scaled by `h`.
   - Update the L1 estimate and error estimate.
   - Raise an evaluation error if `L1_I1` is not finite.
   - Stop if `err <= tolerance * L1_I1`.
8. Store optional outputs and return `I1`.

The loop bound `i < 8U` is hard-coded and documented inline as the number of precomputed levels. Unlike the host path, there is no `m_max_refinements` setting and no call to `extend_refinements()`.

## State And Data Effects

The CUDA coefficient arrays are global device constant state. They are immutable from device code and shared by all callers compiled with this header. The pointer tables and size tables are also `__constant__`, so the routine only reads coefficient state.

`exp_sinh_integrate_impl` itself is stateless except for local accumulators and optional pointer outputs:

- `error`, when non-null, receives the last `abs(I0 - I1)` estimate.
- `L1`, when non-null, receives the accumulated L1 norm approximation `L1_I1`.
- `levels`, when non-null, receives the final level index `i`. If convergence occurs before exhausting the precomputed rows, this is the breaking level; otherwise it can be `8` after the `for` loop terminates naturally.

The function repeatedly invokes the supplied callable `f` with positive abscissas drawn from the exp-sinh transform. Any side effects, memory accesses, device restrictions, or exceptions/error behavior inside `f` are external to this chunk. The routine assumes `f` is callable from device code because `exp_sinh_integrate_impl` is marked `__device__`.

The host initializer tail mutates object members of `exp_sinh_detail<Real, Policy>`: `m_committed_refinements`, `m_t_min`, `m_abscissas`, `m_weights`, and possibly `m_max_refinements`.

## Dependencies

This chunk depends on earlier declarations and implementation details in the same header:

- The class template `exp_sinh_detail<Real, Policy>`, its member variables, and the overload declaration for `init(std::integral_constant<int, 4>)` are defined before this chunk.
- The host `integrate` routine earlier in the file provides the conceptual counterpart for the CUDA implementation, including the same adaptive estimate structure, `min_abscissa`/`max_abscissa` cutoffs, L1-based convergence test, and non-finite L1 error path.
- The beginning of the float128 initializer, including the `m_abscissas` and `m_weights` literals being finalized at line 516, is outside this chunk.

The visible CUDA portion directly depends on:

- CUDA language support for `__constant__` and `__device__`.
- `boost/math/tools/cstdint.hpp` and `boost/math/tools/precision.hpp` for Boost.Math integer/size and numeric helpers.
- `boost/math/constants/constants.hpp` for constants such as `half`; `half_pi` is imported in the device routine but is not used by the visible code after table precomputation.
- `boost/math/special_functions/fpclassify.hpp` for `boost::math::isfinite`.
- `boost/math/policies/error_handling.hpp` for `policies::policy<>` and `policies::raise_evaluation_error`.
- `boost::math::tools::max_value<Real>()` for initial abscissa upper bound.
- Unqualified `abs`, which must be available for the integrand result type `K` and for `Real`; CUDA overload resolution and any user-defined return type must support the expressions used here.

The CUDA path is excluded unless `BOOST_MATH_ENABLE_CUDA` is defined. The host path above it is excluded under `BOOST_MATH_HAS_NVRTC`, so this final chunk participates in several build-mode combinations.

## Risks And Invariants

- The coefficient tables are numeric contract data. Abscissas, weights, pointer-table order, and size-table entries must remain synchronized. A row-size mismatch would cause skipped samples or out-of-bounds device reads.
- The CUDA implementation supports only `float` and `double` `Real` types because only those `coefficients_selector` specializations are visible. Instantiating it for another real type will fail at compile time.
- The hard-coded eight-level refinement limit is an accuracy and convergence invariant. Difficult integrands that require more than the precomputed rows cannot be refined further on this path.
- The loop `while (abscissas_row[j] < min_abscissa)` does not check `j < m_size[i]` before indexing. The algorithm relies on `first_j`, `min_abscissa`, and the monotone abscissa rows being consistent enough that `j` remains valid.
- The convergence test uses `err <= tolerance * L1_I1`. A zero or very small L1 estimate can make convergence strict; a non-finite L1 triggers an evaluation error only inside refinement levels 2-7, not during the initial two table scans.
- `I0 == static_cast<Real>(0)` compares the potentially non-`Real` return type `K` against `Real`. This assumes `K` can be compared with `Real`; complex or custom return types must satisfy the operations used by this device routine.
- `abs(y) * weight` is stored into `Real` accumulators for L1 estimates. This assumes `abs(K)` is convertible to `Real`.
- The error path in CUDA uses the literal function name `"exp_sinh_integrate"` because the device function does not accept the host path's `const char* function` parameter.
- The host float128 tail uses `Q` literals and is guarded by `BOOST_HAS_FLOAT128`. Builds without float128 skip that initializer; builds with compilers lacking compatible suffix support rely on the guard being correct.
- Device constant memory footprint is large because both float and double tables are present in this header when CUDA is enabled. The file's split-array design avoids wasted 2D padding but still embeds all precomputed rows.

## Unresolved Cross-Chunk References

- The requested range begins after the float128 table literals have already started. The full contents of `m_abscissas` and `m_weights` for `std::integral_constant<int, 4>` must be read from the previous chunk.
- The declaration of `exp_sinh_detail`, the meaning of `initializer_selector`, the class members finalized at lines 517-530, and the non-CUDA lazy refinement mechanism are all before this chunk.
- The public host API that calls `exp_sinh_detail<Real, Policy>::integrate` is outside this file or earlier in the file; this chunk only shows the final host initializer tail and the CUDA helper.
- The caller of CUDA `exp_sinh_integrate_impl` is not visible in this chunk. The public CUDA-facing wrapper, if any, must determine `Real`, pass `tolerance`, and provide nullable output pointers.
- The source or generation procedure for the precomputed CUDA coefficient tables is not visible here. Earlier comments in the host initializer include diagnostic code for printing tables, but there is no table-generation script in this range.
- Behavior of `policies::raise_evaluation_error` in CUDA device code, including whether it is usable for all compilation modes, depends on Boost.Math policy/error-handling definitions outside this chunk.
