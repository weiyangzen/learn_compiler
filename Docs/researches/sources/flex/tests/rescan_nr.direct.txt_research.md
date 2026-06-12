# Research: sources/flex/tests/rescan_nr.direct.txt

## Purpose
This two-line fixture drives `rescan_nr.direct.l`. Its alternating `0` and `1` tokens are enough to trigger start-condition pushes and pops repeatedly across multiple rewind-based rescans.

## Important APIs/Data Structures
The file defines no APIs. Its important structure is the exact token order `0000 foo 1111 foo 0000 bar`, which mixes the control digits with filler text consumed by the catch-all rule.

## Control Flow
There is no internal control flow. The associated scanner replays this file four times, using the same bytes to verify state reinitialization.

## Dependencies
It depends directly on `rescan_nr.direct.l` and indirectly on the direct wrapper that passes the filename as an argument. The digits are meaningful only because the scanner assigns special behavior to `0` and `1`.

## Integration Points
This file is integrated as an argv-selected input file, not as generated code. It supports repeated `rewind()` usage in the scanner's `main()` function.

## Risks
Any content change that removes `0` or `1` would weaken the intended state-stack exercise. Since the file is reused across multiple passes, EOF placement and trailing newline shape also matter.

## Test/Build Signals
The file provides no build signals by itself. Success is indicated when the paired test can scan it repeatedly without stale state or crashes.
