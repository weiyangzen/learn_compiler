# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-checkfail

## Purpose
Checks whether a regression-hunt patch identifier corresponds to an SVN revision already known to fail to build.

## Important APIs/Data Structures
Uses `${REG_IDS}` to convert from hunt index to SVN revision and `${REG_FAILLIST}` as the persistent list of known failing revisions.

## Control Flow
It resolves the revision for the supplied index and runs `grep -q "^${REV}$"` against the failure list, letting grep's exit code become the script's answer.

## Dependencies
Requires the `gcc-svn-ids` helper, a populated failure-list file, and basic shell tools.

## Integration Points
Called by `reg-hunt` and `reg-newmid` to skip revisions that have already been proven unbuildable.

## Risks
The script assumes the failure list contains exact revision numbers one per line. Missing or stale entries can waste search time or incorrectly prune candidates.

## Test/Build Signals
The return code is the full interface: zero means "known failure", nonzero means "not listed".
