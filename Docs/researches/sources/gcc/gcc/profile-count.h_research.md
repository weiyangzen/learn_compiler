# Research: sources/gcc/gcc/profile-count.h

## Purpose

`profile-count.h` defines GCC's core value types for profiling: `profile_probability` and `profile_count`, plus the `profile_quality` taxonomy that tracks how trustworthy a profile is. This header is the central arithmetic contract for count/probability propagation across CFG analysis, IPA scaling, AutoFDO/FDO reconciliation, and dump/serialization code.

It is much more than a plain data declaration header: most arithmetic semantics are encoded inline here.

## Important APIs And Data Structures

- `enum profile_quality`: ordered quality lattice from `UNINITIALIZED_PROFILE` through guessed states, `AFDO`, `ADJUSTED`, and `PRECISE`.
- `profile_quality_as_string`, `parse_profile_quality`: textual conversion declarations.
- `safe_scale_64bit` and `slow_safe_scale_64bit`: overflow-aware `(a*b + c/2)/c` helpers.
- `class profile_probability`:
  - 29-bit fixed-point probability plus compressed quality bits.
  - Named constructors such as `never`, `guessed_never`, `very_unlikely`, `even`, `likely`, `always`, `uninitialized`.
  - Conversion helpers for old `REG_BR_PROB_BASE` and RTL note formats.
  - Arithmetic operators `+`, `-`, `*`, `/` with capping and quality propagation.
  - Transformations such as `split`, `invert`, `apply`, `apply_scale`, `sqrt`, `pow`, `combine_with_count`.
  - Predicates such as `initialized_p`, `reliable_p`, `probably_reliable_p`, `verify`, `nonzero_p`.
  - Dump/debug/streaming declarations.
- `struct profile_count`:
  - 60-bit count plus 4-bit `profile_quality`.
  - Constructors and named states such as `zero`, `adjusted_zero`, `afdo_zero`, `guessed_zero`, `one`, `uninitialized`.
  - Compatibility and mode predicates such as `compatible_p`, `ipa_p`, `precise_p`, `reliable_p`, `nonzero_p`, `very_large_p`.
  - Arithmetic operators, scaling, probability application, quality downgrades/upgrades, merge helpers, and comparisons.
  - Interprocedural helpers `ipa`, `adjust_for_ipa_scaling`, `combine_with_ipa_count`, `combine_with_ipa_count_within`.
  - Conversion helpers `to_gcov_type`, `from_gcov_type`, `probability_in`, `to_frequency`, `to_cgraph_frequency`, `to_sreal_scale`.
  - Dump/debug/streaming declarations.

## Control Flow

- Most control flow in this header is value-level rather than traversal-level:
  - Callers construct counts/probabilities from named factories or from raw gcov / legacy representations.
  - Arithmetic operators cap values into legal ranges and lower quality when operations become less trustworthy.
  - Comparison operators are intentionally conservative and often return false when values are uninitialized or not meaningfully comparable.
  - Scaling helpers special-case zero, uninitialized, AFDO/global-zero, and incompatible IPA/local situations before doing arithmetic.
- `profile_probability` uses a compressed quality encoding:
  - `UNINITIALIZED_PROFILE` is represented indirectly.
  - Only qualities at or above `GUESSED` are valid for probabilities.
- `profile_count` keeps stronger distinctions between local guessed counts and globally comparable counts:
  - `ipa()` collapses local-only states into a safe interprocedural form.
  - `compatible_p()` enforces that local and global profiles are not mixed arbitrarily.

## Dependencies

- The header forward-declares `function`, `profile_count`, and `sreal`, keeping compile-time dependencies modest.
- It assumes GCC core integer types and gcov-related types/macros are already available from surrounding includes.
- Several inline operations depend on GCC assertion macros and math helpers such as `MIN`, `MAX`, and `GCC_VERSION`.

## Integration Points

- CFG profile reconstruction in `profile.cc` uses `profile_count` and `profile_probability` as its canonical numeric representation.
- Callgraph and IPA code use the global/local compatibility model and scaling helpers.
- RTL branch probability notes still interoperate through `from_reg_br_prob_note` and `to_reg_br_prob_note`.
- LTO and dump/debug code depend on the declared streaming and formatting functions implemented in `profile-count.cc`.

## Risks

- This header embeds many invariants inline. Small changes to arithmetic, capping, or quality propagation affect wide portions of the compiler.
- Compatibility rules between local guessed counts and interprocedural counts are subtle and can trigger assertions if violated.
- The code intentionally preserves legacy interfaces such as `REG_BR_PROB_BASE` conversions; those are lossy and can conceal precision/quality distinctions.
- The bit-field layout and ARM-specific alignment workaround show that ABI/layout details matter for this type.

## Test/Build Signals

- There are numerous inline `gcc_checking_assert` guards, suggesting these types are expected to be exercised under checking builds.
- The `GTY` annotations indicate these types participate in GCC's GC/type metadata pipeline, which is a build-system integration signal.
- The comments are unusually explicit about semantics such as guessed vs precise profiles, AFDO zero handling, and legacy conversions, which serves as an important maintenance contract in the absence of header-local tests.
