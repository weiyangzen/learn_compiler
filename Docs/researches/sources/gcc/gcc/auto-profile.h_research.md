# Research: sources/gcc/gcc/auto-profile.h

## Purpose
`auto-profile.h` is the public declaration surface for GCC's AutoFDO implementation. It exposes the small set of lifecycle and early-inline hooks implemented in `auto-profile.cc`, plus the AutoFDO version constant and hotness threshold global used by other compiler subsystems.

## Important APIs/Data Structures
- `#define AUTO_PROFILE_VERSION 3`: version tag for the AutoFDO profile format expected by the implementation.
- `read_autofdo_file()`: loads and initializes AutoFDO state from the configured profile file.
- `end_auto_profile()`: releases the global AutoFDO data structures after use.
- `afdo_callsite_hot_enough_for_early_inline(struct cgraph_edge *)`: answers whether a call edge is hot enough to justify AFDO-driven early inlining.
- `afdo_vpt_for_early_inline(cgraph_node *node)`: tries speculative indirect-call promotion during early inlining so the IR better matches the profiled binary.
- `remove_afdo_speculative_target(cgraph_edge *)`: removes an already-consumed speculative target from AutoFDO profile data.
- `extern gcov_type afdo_hot_bb_threshold`: global threshold separating "possibly hot" from cold AFDO counts.
- `maybe_hot_afdo_count_p(profile_count count)`: helper to classify a `profile_count` against that threshold.

## Control Flow
1. A driver or pass that enables AutoFDO calls `read_autofdo_file()` early in IPA setup.
2. IPA consumers query `afdo_callsite_hot_enough_for_early_inline()` and `afdo_vpt_for_early_inline()` while deciding early inline/speculation behavior.
3. If a speculative target is used, `remove_afdo_speculative_target()` prevents reapplying the same profile-driven choice later.
4. After AFDO consumers are finished, `end_auto_profile()` tears down the global profile state.
5. Throughout the pipeline, code can use `maybe_hot_afdo_count_p()` and `afdo_hot_bb_threshold` for hot/cold classification.

## Dependencies
- Depends on opaque GCC types declared elsewhere:
  - `cgraph_edge`
  - `cgraph_node`
  - `gcov_type`
  - `profile_count`
- It does not include those types directly; instead, users are expected to include the normal GCC infrastructure headers before or alongside this header.

## Integration Points
- Included by IPA and profile-related passes that need to load or query AutoFDO state.
- Defines the boundary between the large implementation in `auto-profile.cc` and the rest of GCC; callers do not manipulate AutoFDO internals directly.
- The header-level API is intentionally small, which keeps other passes coupled only to high-level lifecycle, hotness, and speculative-promotion decisions.

## Risks
- Because the header exposes lifecycle functions but not ownership guards, callers must invoke them in the correct order; misuse can leave globals uninitialized or dangling.
- `afdo_hot_bb_threshold` is mutable global state. Consumers assume it has been initialized from a real profile before using `maybe_hot_afdo_count_p()`.
- The sparse declaration set means most behavioral details are implicit; incorrect assumptions by a caller about when profile state is available could surface only at runtime.

## Test/Build Signals
- The presence of `AUTO_PROFILE_VERSION` is a clear build-time compatibility signal for the expected AFDO format.
- The header’s exported functions map directly to pass/lifecycle events in `auto-profile.cc`, so tests enabling `-fauto-profile` or early AFDO inlining exercise this surface.
- No self-contained tests or build logic live in the header; verification depends on the implementation’s pass integration and GCC checking/dump output.
