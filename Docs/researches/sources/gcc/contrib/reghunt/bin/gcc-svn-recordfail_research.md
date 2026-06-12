# Research: sources/gcc/contrib/reghunt/bin/gcc-svn-recordfail

## Purpose
Appends the SVN revision corresponding to a failed regression-hunt index into the persistent known-failures list.

## Important APIs/Data Structures
Uses `${REG_IDS}` to map hunt index to revision and appends that revision to `${REG_FAILLIST}`.

## Control Flow
It reads the single positional ID, resolves the revision, and echoes it to the failure-list file.

## Dependencies
Requires a valid `REG_IDS` helper and writable `REG_FAILLIST`.

## Integration Points
Called by `reg-hunt` after a build failure when failure skipping is enabled so future midpoint selection can avoid retrying the same bad revision.

## Risks
The file is append-only and unsorted, so duplicates accumulate. There is no locking, which can matter if multiple hunts share the same fail list.

## Test/Build Signals
The presence of the appended revision in `${REG_FAILLIST}` is the only signal.
