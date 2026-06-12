# Research: sources/gcc/contrib/reghunt/bin/reg-newmid

## Purpose
Chooses an alternate patch identifier inside the current search range when the normal midpoint fails to build.

## Important APIs/Data Structures
Given `LOW` and `HIGH`, it computes eleven weighted interior points (`MID01`..`MID11`) and tests them in a fixed heuristic order. It uses `${REG_CHECKFAIL}` and `${REG_FAILLIST}` indirectly to avoid already-known failing revisions.

## Control Flow
The script derives a prioritized `MIDLIST`, skips the low endpoint, queries each candidate with `REG_CHECKFAIL`, and prints the first candidate not already known to fail. If none remain, it prints `0` and exits nonzero.

## Dependencies
Requires shell arithmetic support and a functioning `REG_CHECKFAIL` helper.

## Integration Points
Used by `reg-hunt` as an optional recovery mechanism so a build failure does not immediately abort the entire binary search.

## Risks
The heuristic ordering is static and only knows about previously recorded failures, not about why they happened or whether ranges of revisions are bad. It also does not protect against selecting the same problematic candidate repeatedly unless the failure gets recorded.

## Test/Build Signals
The printed candidate ID or `0` is the interface consumed by `reg-hunt`.
