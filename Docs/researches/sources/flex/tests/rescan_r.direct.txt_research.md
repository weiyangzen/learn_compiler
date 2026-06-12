# Research: sources/flex/tests/rescan_r.direct.txt

## Purpose
This fixture supplies the token stream for the reentrant rescan test. Its two identical lines provide stable input for both scanner-reuse and fresh-scanner phases in `rescan_r.direct.l`.

## Important APIs/Data Structures
No APIs are defined here. The key data structure is the repeated textual sequence containing `0` and `1`, which the scanner interprets as state-transition triggers.

## Control Flow
The file itself has none. The paired test reads it multiple times through rewinds and separate scanner instances, using identical input to isolate lifecycle behavior.

## Dependencies
It depends on the rule logic in `rescan_r.direct.l` and on wrapper logic that passes the path as a command-line argument. The content is meaningful only in that consumer context.

## Integration Points
The file participates in a direct-run test rather than a generated-source pipeline. It is a stable input asset used repeatedly in two execution modes.

## Risks
Because the same file is used for both phases, accidental edits can invalidate both reuse and fresh-instance coverage at once. Small fixtures also make it easy to miss missing-edge-case coverage.

## Test/Build Signals
The file emits no build signals. Runtime success is the absence of reentrant state leakage while scanning this content in both phases.
