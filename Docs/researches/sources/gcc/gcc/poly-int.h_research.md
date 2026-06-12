# Research: sources/gcc/gcc/poly-int.h

## Purpose
`poly-int.h` implements GCC's polynomial integer abstraction for sizes and offsets whose exact value depends on runtime properties, such as scalable vector lengths. It provides the `poly_int` template, type traits, arithmetic/comparison/alignment helpers, range predicates, and printing/GC hooks needed to make polynomial quantities usable across the compiler.

## Important APIs/data structures
- Core traits:
  - `poly_coeff_traits`
  - `poly_coeff_pair_traits`
  - `poly_int_traits`
  - `poly_result`
  - SFINAE helpers `if_lossless`, `if_nonpoly`, `if_nonpoly2`, `if_poly`
- Core class:
  - `template<unsigned int N, typename C> class poly_int`
  - key methods include constructors, assignment/update operators, `is_constant`, `to_constant`, `from`, `to_shwi`, `to_uhwi`, `force_shwi`, and `force_uhwi`
- Arithmetic and wide-int integration:
  - operators `+`, `-`, unary `-`, `~`, `*`, `<<`
  - `wi::add`, `wi::sub`, `wi::mul`, `wi::neg`, `wi::lshift`, `wi::sext`, `wi::zext`, `wi::shwi`, `wi::uhwi`
- Reasoning helpers:
  - `maybe_eq`, `maybe_ne`, `maybe_lt`, `maybe_le`, `ordered_p`, `ordered_min`, `ordered_max`
  - `lower_bound`, `upper_bound`, `coeff_gcd`, `common_multiple`, `force_common_multiple`
  - alignment helpers such as `can_align_p`, `force_align_up`, `force_align_down`, `force_align_*_and_div`, `known_alignment`
  - divisibility helpers such as `constant_multiple_p`, `multiple_p`, `exact_div`, `can_div_trunc_p`, `can_div_away_from_zero_p`
  - range helpers such as `known_size_p`, `maybe_in_range_p`, `ranges_maybe_overlap_p`, `ranges_known_overlap_p`, `known_subrange_p`, `endpoint_representable_p`

## Control flow
- Most logic is template-inline and compile-time specialized rather than centralized runtime control flow.
- `poly_int` itself stores `N` coefficients and treats the value as a polynomial with `N - 1` indeterminates.
- The file organizes behavior into layers:
  - trait selection decides promotion, signedness, and result types;
  - `poly_int` constructors/assignment populate coefficients efficiently using `POLY_SET_COEFF`;
  - arithmetic operators and `wi::` overloads apply the corresponding operation coefficient-wise;
  - `maybe_*` and `known_*` predicates reason conservatively about partial orders when values are not fully constant;
  - alignment and divisibility helpers encode common compiler invariants in assertion-backed helpers;
  - range helpers interpret polynomial values as positions/sizes for overlap and subrange reasoning.
- Several APIs intentionally assert preconditions instead of rechecking them dynamically, especially `to_constant`, `force_align_*`, `exact_div`, and `force_common_multiple`.

## Dependencies
- Depends heavily on GCC's wide-int infrastructure through `wi::` traits, result macros, and arithmetic helpers.
- Uses target-level configuration such as `NUM_POLY_INT_COEFFS`, `HOST_WIDE_INT`, `WIDE_INT_MAX_PRECISION`, and `POLY_INT_CONVERSION`.
- Is the implementation substrate for [`poly-int-types.h`](/home/sansha-2/Github/learn_compiler/sources/gcc/gcc/poly-int-types.h) and for any middle-end code using `offset_int`-like polynomial quantities.

## Integration points
- The header is designed to let existing GCC arithmetic and comparison patterns work with polynomial quantities by mirroring `wi::` interfaces.
- It supports target-dependent scalable modes, stack/data layout computations, and overlap/bounds analysis without forcing all values to become constants.
- `print_dec` and `print_hex` integrate polynomial integers with GCC's debug/dump streams.
- Empty `gt_ggc_mx`/`gt_pch_nx` hooks make the type compatible with GCC's GC/PCH machinery.

## Risks
- The file encodes a partial-order world, not a total-order one. Callers that assume ordinary integer ordering can easily misuse `known_*` and `maybe_*` predicates.
- Many APIs rely on comments documenting why a value is constant or why non-constant coefficients are aligned. Violating those assumptions trips assertions or silently causes wrong reasoning in release builds.
- Template density and macro-assisted type deduction make error messages and maintenance difficult; small signature changes can cascade widely.
- Some helpers only support `N <= 2` for meaningful symbolic comparison (`maybe_eq_2` and related logic), so generalization beyond current target needs would be nontrivial.
- Overflow and divisibility code works hard to avoid undefined behavior, but the reasoning is subtle and easy to regress.

## Test/build signals
- The header comment explicitly says tests for `poly-int.h` live in `testsuite/gcc.dg/plugin` because selftests would cost too much binary size. That is the clearest testing signal in the assigned files.
- Strong assertion density (`gcc_checking_assert`, `gcc_unreachable`, `STATIC_ASSERT`) makes checking builds important for validation.
- Because nearly everything is inline template code, build signal is immediate and broad: type mismatches or trait regressions will surface during compilation of many consumers.
