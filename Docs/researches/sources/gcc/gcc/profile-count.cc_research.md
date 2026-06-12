# Research: sources/gcc/gcc/profile-count.cc

## Purpose

`profile-count.cc` implements GCC's arithmetic and serialization logic for profile counts and profile probabilities. It turns the value-layer declarations from `profile-count.h` into operational code used by CFG profiling, IPA profile propagation, AutoFDO/FDO comparison, legacy frequency conversions, and LTO streaming.

This file does not build profiles from CFGs itself. Instead, it supplies the numeric model used by `profile.cc` and other passes that need count/probability math with quality tracking.

## Important APIs And Data Structures

- `profile_quality_names` and `profile_quality_display_names`: textual mappings for `profile_quality`.
- `profile_quality_as_string`, `parse_profile_quality`: string conversion and parsing helpers.
- `profile_count` methods implemented here:
  - `dump`, `debug`
  - `differs_from_p`
  - `stream_in`, `stream_out`
  - `to_frequency`, `to_cgraph_frequency`, `to_sreal_scale`
  - `adjust_for_ipa_scaling`
  - `combine_with_ipa_count`, `combine_with_ipa_count_within`
  - `from_gcov_type`
  - `operator*(const sreal&)`, `operator*=(const sreal&)`
  - `force_nonzero`
- `profile_probability` methods implemented here:
  - `dump`, `debug`
  - `differs_from_p`, `differs_lot_from_p`
  - `stream_in`, `stream_out`
  - `combine_with_count`
  - `to_sreal`, `sqrt`, `pow`
- `slow_safe_scale_64bit`: fallback scaled-multiply/divide helper using 128-bit wide-int arithmetic.

Important data semantics visible in this file:

- Both counts and probabilities carry quality metadata, and operations often intentionally degrade quality to `ADJUSTED`, `GUESSED`, or other lower-trust states.
- Legacy frequency interfaces still exist even though comments explicitly mark them as compatibility-oriented rather than ideal APIs.

## Control Flow

- Text conversion is straightforward:
  - `profile_quality_as_string` indexes the static name table.
  - `parse_profile_quality` linearly scans the same table.
- Dumping paths:
  - `profile_count::dump` optionally normalizes against the function entry-block count and prints a relative frequency if that CFG context is available.
  - `profile_probability::dump` prints named edge cases such as `never` and `always` or a percentage plus quality suffix.
- Serialization paths:
  - `profile_count::stream_in/out` and `profile_probability::stream_in/out` move value-plus-quality pairs through GCC's LTO/data-streamer abstractions.
- Arithmetic/analysis paths:
  - `slow_safe_scale_64bit` is used only when the fast inline helper in the header cannot safely compute `(a*b + c/2)/c`.
  - `to_frequency` and `to_cgraph_frequency` convert richer count objects into old integer-frequency domains.
  - `to_sreal_scale` converts relative counts to `sreal`, with special handling for zeros and AFDO-zero semantics.
  - `adjust_for_ipa_scaling` normalizes numerator/denominator pairs before cross-function scaling to avoid degenerate zero behavior.
  - `combine_with_ipa_count` and `combine_with_ipa_count_within` merge local and interprocedural profile knowledge while preserving compatibility classes.
  - `combine_with_count` merges two probabilities weighted by the counts they apply to.
  - `sqrt` and `pow` provide higher-level probability transformations used by optimization heuristics.
  - `force_nonzero` uses `profile_info->cutoff` when available to avoid artificially tiny nonzero replacements after inconsistent-profile recovery.

## Dependencies

- Uses `profile-count.h` for type declarations and inline arithmetic.
- Depends on CFG/function context from `basic-block.h`, `function.h`, and `cfg.h` for entry-block scaling and legacy frequency conversion.
- Uses `data-streamer.h` for LTO/input-output serialization.
- Uses `sreal.h` and `wide-int.h` for scaled-real and overflow-safe integer arithmetic.
- Includes `profile.h` for access to global profile summary state such as `profile_info`.
- Includes `options.h`, `tree.h`, `gimple.h`, and `cgraph.h` because count/probability consumers span those subsystems.

## Integration Points

- `profile.cc` depends on this file for converting raw gcov counts into `profile_count` and for computing `profile_probability` on CFG edges.
- IPA and callgraph code can use the interprocedural helpers and cgraph-frequency conversions.
- LTO readers/writers use the `stream_in/out` methods.
- Dump and debug infrastructure uses the `dump`/`debug` methods to expose profile state in developer-facing output.

## Risks

- The quality-tracking rules are subtle. Incorrect downgrading or preservation of `profile_quality` can make later optimization decisions unsound even if raw counts look plausible.
- Legacy frequency conversion APIs intentionally lose information; code that leans too hard on them can flatten nuanced profile states into coarse integers.
- `force_nonzero` depends on external global profile summary state when available, so behavior can vary by compilation context.
- AFDO zero and global-zero cases are treated specially in several helpers; those semantics are easy to misuse if a caller assumes ordinary arithmetic on zero-counts.

## Test/Build Signals

- The implementation is dense with `gcc_checking_assert`, showing many invariants are intended to be verified in checking builds.
- LTO streaming entry points are explicit build/integration signals: binary compatibility of serialized profile state matters.
- Debug and dump methods provide direct observability for manual validation.
- Comments repeatedly label some APIs as legacy and lossy, which is a maintenance signal for future refactoring or cautious use.
