# Research: sources/gcc/contrib/reghunt/bin/reg-test

## Purpose
Runs update/build/test cycles for an explicit list of patch identifiers without doing a binary search.

## Important APIs/Data Structures
The config file defines `REG_IDLIST`, `REG_UPDATE`, `REG_BUILD`, and `REG_TEST`, with optional `VERBOSITY`, `DATE_IN_MSG`, and `REG_STOP`. `process_patch()` simply invokes the three configured helper stages in order for each ID.

## Control Flow
After sourcing and validating the config, the script iterates through `REG_IDLIST`, aborting cleanly if the stop file appears. Each ID is updated, built, and tested; failures in update or build are logged but do not stop the outer loop.

## Dependencies
Requires Bash plus the configured helper executables.

## Integration Points
Useful for spot-checking selected revisions before or after a full `reg-hunt`, and used by `examples/testall` for queue-driven batch testing.

## Risks
Because there is no search invariant, operator discipline is needed to choose meaningful ID lists. The script also relies on helper tools for all substantive work and logging.

## Test/Build Signals
The sequence of per-ID helper outputs and the final `done` message are the visible signals. Exit status primarily reflects top-level configuration errors.
