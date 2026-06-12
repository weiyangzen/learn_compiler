# Research: sources/gcc/gcc/lower-subreg.h

## Purpose
This header defines the target-dependent policy data consumed by `lower-subreg.cc`. It describes which wide moves, zero-extends, and shifts are worth decomposing into word-sized operations, and it exposes the current target instance of that policy.

## Important APIs/Data Structures
- `struct lower_subreg_choices`
  - `bool move_modes_to_split[MAX_MACHINE_MODE]`: marks wide modes whose moves should be split.
  - `bool splitting_zext`: marks whether zero-extends from `word_mode` to `twice_word_mode` should be split.
  - `bool splitting_ashift[MAX_BITS_PER_WORD]`
  - `bool splitting_lshiftrt[MAX_BITS_PER_WORD]`
  - `bool splitting_ashiftrt[MAX_BITS_PER_WORD]`
  - `bool something_to_do`: coarse fast-path flag indicating at least one profitable split exists.
- `struct target_lower_subreg`
  - `scalar_int_mode_pod x_twice_word_mode`: the integer mode twice as wide as `word_mode`.
  - `lower_subreg_choices x_choices[2]`: policy slots for size optimization and speed optimization.
- Global accessors:
  - `extern struct target_lower_subreg default_target_lower_subreg;`
  - `extern struct target_lower_subreg *this_target_lower_subreg;` when `SWITCHABLE_TARGET`
  - otherwise `this_target_lower_subreg` is a macro alias to `&default_target_lower_subreg`

## Control Flow
1. Target initialization code in `lower-subreg.cc` fills `default_target_lower_subreg` or the current switchable-target instance.
2. `init_lower_subreg()` computes profitable split decisions and stores them in `x_choices[0]` for size and `x_choices[1]` for speed.
3. The three lower-subreg RTL passes read `this_target_lower_subreg` to decide whether a mode or operation should actually be decomposed in the current function.

## Dependencies
- Requires machine-mode constants and types such as:
  - `MAX_MACHINE_MODE`
  - `MAX_BITS_PER_WORD`
  - `scalar_int_mode_pod`
  - `SWITCHABLE_TARGET`
- These are expected to come from the surrounding GCC backend headers included before this header.

## Integration Points
- This header is the policy bridge between target-specific cost initialization and the RTL decomposition logic in `lower-subreg.cc`.
- Switchable-target support means the same pass logic can consult per-target policy state rather than only a process-global singleton.
- Any backend that influences move or shift costs indirectly affects the contents and meaning of these structures.

## Risks
- The arrays encode policy at machine-mode and bit-offset granularity, so off-by-one or mode-selection mistakes in initialization would propagate directly into transform legality/profitability decisions.
- `something_to_do` is a coarse early-exit flag; if it is not maintained consistently with the detailed arrays, the pass could skip useful work or run unnecessarily.
- `x_choices[2]` relies on a stable convention that index `0` means size and index `1` means speed. That contract is implicit in comments and implementation, not a stronger typed enum.

## Test/Build Signals
- Header/implementation drift would surface quickly because `lower-subreg.cc` directly indexes and mutates these fields throughout its cost and rewrite logic.
- Functional coverage is indirect: target-specific lower-subreg behavior, especially when toggling optimize-for-size vs optimize-for-speed, is the main signal that these declarations are wired correctly.
