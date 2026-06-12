# Research: sources/gcc/contrib/reghunt/date_based/reg_search

## Purpose
Performs a binary search over a date range to narrow down when test behavior changed, analogous to `reg-hunt` but driven by timestamps rather than patch IDs.

## Important APIs/Data Structures
Configuration defines `LOW_DATE`, `HIGH_DATE`, `REG_UPDATE`, `REG_BUILD`, `REG_TEST`, and optional `DELTA`, `FIRST_MID`, `HAS_CHANGES`, `REG_FINISH`, `SKIP_LOW`, and `SKIP_HIGH`. State variables `LATER_THAN`, `EARLIER_THAN`, `VALID_RANGE`, and `LATER` mirror the patch-based driver.

## Control Flow
The script converts low/high dates to epoch seconds, verifies endpoint behavior, then repeatedly chooses a midpoint date until the remaining interval is smaller than `DELTA`. `process_date()` can short-circuit builds by consulting `HAS_CHANGES`, otherwise it updates sources for the date, builds, runs the predicate test, and narrows the range according to the returned direction.

## Dependencies
Requires Bash, GNU `date`, and helper scripts for updating sources by date, building, and testing.

## Integration Points
Used when the regression is easier to reason about chronologically than via a precomputed changeset list, or as a precursor to later ID-based searches.

## Risks
It shares the same monotonicity assumptions as `reg-hunt` and adds date-mapping complexity. The optional `HAS_CHANGES` optimization can misclassify intervals if its notion of "no differences" is wrong.

## Test/Build Signals
The result is the final narrowed interval printed as `Continue search between ... and ...`, plus any extra reporting done by `REG_FINISH`.
