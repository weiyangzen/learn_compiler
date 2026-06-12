# Chunk Research: chunk_24112c511b9d_0002

Source path: `sources/llvm-project/third-party/boost-math/include/boost/math/quadrature/detail/tanh_sinh_detail.hpp`
Line range: 825-879

## Scope

This chunk closes the `BOOST_HAS_FLOAT128` initializer for `boost::math::quadrature::detail::tanh_sinh_detail<Real, Policy>` and defines the shared `prune_to_min_complement` helper. The first visible line is the tail of the Float128 precomputed `m_weights` table; the chunk then initializes `m_first_complements`, commits the available precomputed refinement rows, reconciles requested maximum refinements with available/preallocated vectors, sets tanh-sinh metadata, calls pruning, closes the Float128 conditional block, and ends the header.

## APIs And Data Defined

- Completes `tanh_sinh_detail<Real, Policy>::init(const Real& min_complement, const std::integral_constant<int, 4>&)`, the initializer selected for binary floating-point types up to Float128 precision when `BOOST_HAS_FLOAT128` is enabled.
- Initializes `m_first_complements` to `{ 1, 0, 1, 1, 3, 5, 11, 22 }`, matching the eight precomputed Float128 refinement rows in the table literal.
- Sets `m_committed_refinements` to `m_abscissas.size() - 1`, using `boost::math::detail::atomic_unsigned_integer_type` when both `BOOST_MATH_HAS_THREADS` and atomic support are available, otherwise assigning the non-atomic member.
- Defines `prune_to_min_complement(const Real& m)`, a private helper declared earlier in the class and called by every initializer path that installs precomputed tables.
- Uses the existing static helper `t_from_abscissa_complement(Real(0.5))` to initialize `m_t_crossover`, the cutoff used by generated refinement rows to decide whether stored abscissas are direct values or endpoint complements.

## Control Flow

The Float128 initializer tail has straight-line setup followed by one branch:

1. Commit the currently materialized table rows as the highest available refinement.
2. If the user-requested `m_max_refinements` is at least the number of precomputed rows, resize `m_abscissas`, `m_weights`, and `m_first_complements` to `m_max_refinements + 1`; later calls to `extend_refinements()` populate those empty rows lazily.
3. Otherwise clamp `m_max_refinements` down to `m_abscissas.size() - 1`, preventing callers from asking for rows beyond the precomputed table when no extra storage was requested.
4. Set `m_t_max` from `m_inital_row_length` and compute `m_t_crossover`.
5. Call `prune_to_min_complement(min_complement)`.

`prune_to_min_complement` first checks `m > tools::min_value<Real>() * 4`; only non-near-minimum complement thresholds trigger pruning. It then iterates rows while the row index is in range and the row is non-empty. For each populated row, it uses `std::lower_bound` with a custom comparator ordering by decreasing `fabs(value)` to find the first entry whose absolute value is no longer larger than the threshold. If such an entry exists, it erases the suffix from `m_abscissas[row]` and erases the matching suffix from `m_weights[row]`.

## State And Data Effects

This chunk mutates only the `tanh_sinh_detail` instance being initialized:

- `m_first_complements` records the first index in each row that stores endpoint complements rather than direct abscissas.
- `m_committed_refinements` controls which rows are safe to read through `get_abscissa_row`, `get_weight_row`, and `get_first_complement_index`; in threaded builds it participates in the class's atomic/lazy-extension protocol.
- `m_abscissas`, `m_weights`, and `m_first_complements` may be resized to cover requested future refinements.
- `m_max_refinements` may be reduced if the caller requested fewer rows than the precomputed Float128 table provides.
- `m_t_max` and `m_t_crossover` set the bounds and representation switch point for future row generation.
- `prune_to_min_complement` permanently removes table entries whose endpoint complement magnitude is below `min_complement`, keeping weight rows aligned with abscissa rows.

## Dependencies

- Compile-time availability depends on `BOOST_HAS_FLOAT128`; the `Q` numeric literals and this `init(..., integral_constant<int, 4>)` overload are hidden when Float128 support is unavailable.
- Threaded-state assignment depends on `BOOST_MATH_NO_ATOMIC_INT`, `BOOST_MATH_HAS_THREADS`, and Boost's atomic typedefs from `boost/math/tools/atomic.hpp`.
- Pruning depends on `boost::math::tools::min_value<Real>()`, `std::lower_bound`, `std::vector::erase`, and `std::fabs`.
- The table layout is coupled to earlier class methods: `extend_refinements()` appends rows using `m_t_max`, `m_t_crossover`, `abscissa_at_t`, `abscissa_complement_at_t`, and `weight_at_t`; `integrate()` later consumes corresponding `m_abscissas` and `m_weights` rows.
- The chunk closes namespace nesting and the header include guard, so it depends on declarations and namespace openings from earlier chunks.

## Risks And Invariants

- The visible line 825 is only the end of a very large `m_weights` row. Any corruption in adjacent precomputed Float128 constants would silently alter quadrature accuracy.
- `m_first_complements` must stay consistent with the corresponding precomputed rows. If the indices do not match the direct-abscissa/complement split, integration and generated refinement rows can interpret endpoint values incorrectly.
- `m_abscissas[row]` and `m_weights[row]` must remain the same length. The pruning code relies on erasing weights after abscissas and computes the weight erase start from the new abscissa length.
- The `lower_bound` comparator assumes each row is sorted by decreasing absolute value. If a precomputed row is not in that order, pruning can remove the wrong suffix or leave unusable tiny complements.
- The pruning loop stops at the first empty row. This is safe for the current initialization pattern, where precomputed rows are contiguous and resized future rows are empty after them; sparse non-empty rows after an empty row would not be pruned.
- `m_committed_refinements` is set before optional resizing. This is intentional: empty future rows are allocated but not committed until lazy generation fills them.
- In non-threaded builds `m_committed_refinements` is an `unsigned`, while sizes are `std::size_t`; extremely large refinement counts could narrow, though practical values are bounded by table growth and memory.

## Unresolved Cross-Chunk References

- Lines before 825 contain the start of the Float128 initializer, including `m_inital_row_length = 9`, vector reserves, all `m_abscissas` rows, and most of `m_weights`.
- The class declaration, member fields, accessor methods, lazy `extend_refinements()` logic, and mathematical helper functions are earlier in the file.
- The `integrate()` implementation that consumes the initialized/pruned rows is earlier in the file and is not visible in this chunk.
- Other initializer overloads for selector values 0 through 3 are earlier chunks; they share the same resize, commit, crossover, and prune pattern but target different precision tiers.
- The actual definitions behind `tools::min_value`, Boost atomic typedefs, assertion behavior, and Float128 feature detection come from included Boost headers outside this file.
