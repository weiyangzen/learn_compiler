# Research: sources/distcc/src/mon-text.c

## Purpose
- Implements `distccmon-text`, a text-mode monitor for currently running distcc jobs.

## Important APIs/Data Structures
- Contains `usage` and `main`.
- Consumes `struct dcc_task_state` lists from `dcc_mon_poll` and formats `enum dcc_phase` via `dcc_get_phase_name`.

## Control Flow
- `main` reads an optional delay argument, configures tracing, and then either polls once or loops with `usleep`.
- On each iteration it calls `dcc_mon_poll`, prints one line per task, and frees the list with `dcc_task_state_free`.

## Dependencies
- Depends on `mon.h` plus unlisted state/phase helpers.
- Uses standard output buffering and simple sleep-based refresh logic.

## Integration Points
- Serves as the stable-ish command-line consumer of the monitoring API described in `mon.h`.
- Also acts as the fallback monitor path for environments without the GTK UI.

## Risks
- Text output is convenient but fragile for downstream parsers, a limitation explicitly discussed in `mon.h`.
- Repeated polling plus full-list printing can become noisy on fast-changing builds.

## Test/Build Signals
- Standalone utility with a straightforward CLI surface.
- Good fit for integration tests that inject fake state files and compare rendered output shape.
