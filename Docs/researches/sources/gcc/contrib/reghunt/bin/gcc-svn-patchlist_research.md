# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-patchlist

## Purpose
Builds a `reghunt` changeset list for an SVN branch over a date range, filtering out irrelevant commits and formatting each result for later ID translation.

## Important APIs/Data Structures
Outputs lines shaped like `id|rev|author|date|branch`, exactly the format consumed by `gcc-svn-ids`. Inputs are `LOW_DATE`, `HIGH_DATE`, and an optional branch alias that is normalized to an SVN branch path.

## Control Flow
The script resolves a canonical branch name, queries SVN for the revision at `LOW_DATE`, then runs `svn log --quiet` from that revision through `HIGH_DATE`. An AWK filter drops separators, `(no author)` entries, and `gccadmin` commits, strips the `r` prefix, numbers results sequentially, and appends the branch name.

## Dependencies
Requires Bash, `svn`, `awk`, UTC date handling, and `${REG_SVN_REPO}` pointing at the GCC SVN repository.

## Integration Points
This is the producer for `${REG_CHANGESET_LIST}`, so it seeds all later lookup, reporting, and binary-search activity in the SVN-based hunt workflow.

## Risks
Branch alias handling is partly hard-coded for old GCC branches, and unknown branches fall through without validation. The script also assumes SVN's log output format and time semantics remain stable.

## Test/Build Signals
No dedicated tests exist. A plausible monotonic `id|rev|author|date|branch` output over the requested date range is the main validation signal.
