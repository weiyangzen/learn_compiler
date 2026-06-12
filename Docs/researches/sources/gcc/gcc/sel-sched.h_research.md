# Research: sources/gcc/gcc/sel-sched.h

## Purpose
`sel-sched.h` is the minimal public header for GCC's selective scheduler pass. It exposes the pass entry point and a debug-oriented skip predicate without leaking the implementation details from `sel-sched.cc`.

## Important APIs/Data Structures
- `run_selective_scheduling(void)`: top-level entry for executing selective scheduling across all regions of the current function.
- `maybe_skip_selective_scheduling(void)`: boolean helper that allows callers or debugging infrastructure to bypass the pass.
- The header defines no structs, enums, or inline helpers; it intentionally keeps the interface narrow.

## Control Flow
- The header itself contains no executable control flow.
- Its declarations map external callers into the implementation in `sel-sched.cc`, where `maybe_skip_selective_scheduling()` checks debug counters and `run_selective_scheduling()` performs full pass initialization, region scheduling, and teardown.

## Dependencies
- Depends only on standard include guards in this file; it does not include other GCC headers directly.
- The declared signatures rely on types available through translation units that include this header, but only use plain `void` and `bool`.

## Integration Points
- Included by scheduler-related GCC code that needs to invoke selective scheduling or query whether it should be skipped.
- Acts as the API boundary between the large implementation file and the rest of the scheduler pipeline.

## Risks
- Because the interface is intentionally tiny, most behavioral contracts are implicit; callers must already know pass preconditions from surrounding scheduler infrastructure.
- Any signature drift between this header and `sel-sched.cc` would break the build immediately because there is no wrapper layer.

## Test/Build Signals
- Build signal is straightforward: successful compilation/linking confirms the declarations match the implementation.
- There are no local selftests or assertions in the header; functional validation depends on pass-level scheduler tests and builds that exercise `run_selective_scheduling()`.
