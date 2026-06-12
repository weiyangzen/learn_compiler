# Research: sources/gcc/contrib/reghunt/bin/reg-hunt

## Purpose
Performs a binary search over a range of patch identifiers to find the first GCC revision where a testcase's behavior changes.

## Important APIs/Data Structures
The configuration file defines `LOW_PATCH`, `HIGH_PATCH`, `REG_UPDATE`, `REG_BUILD`, `REG_TEST`, and optional hooks such as `REG_REPORT`, `REG_FINISH`, `REG_NEWMID`, `REG_CHECKFAIL`, and `REG_RECORDFAIL`. Internal state centers on `LATER_THAN`, `EARLIER_THAN`, `FIRST_MID`, `VALID_RANGE`, and `LATER`, where `REG_TEST` must return `1` for "search later" and `0` for "search earlier".

## Control Flow
The script sources the config, verifies endpoint behavior unless skipped, then repeatedly chooses a midpoint, updates sources, builds, and runs the predicate test. If a build fails and midpoint-recovery support is configured, it asks `REG_NEWMID` for an alternate candidate; otherwise it narrows the search range according to the test result until only the changing boundary remains, then reports it and calls the finish hooks.

## Dependencies
Requires Bash and a consistent suite of helper scripts for source update, build, testing, ID mapping, failure caching, and optional reporting.

## Integration Points
This is the core orchestration engine of the `reghunt` subsystem. Everything else in `reghunt/bin` is effectively a plugin or helper for its workflow.

## Risks
Correctness depends on the monotonicity assumption that test behavior changes only once over the searched range. Build failures, flaky tests, or non-monotonic regressions can invalidate the binary search and require manual intervention.

## Test/Build Signals
Its primary outputs are progress messages, preserved current-range hints on error, and the final "Test result changes with id ..." line. Build/test success is delegated to configured helper exits.
