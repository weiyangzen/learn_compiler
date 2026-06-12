# Research: sources/cargo/src/cargo/util/progress.rs

## Purpose
This module implements Cargo's terminal progress bar and progress-report integration, including throttling, width management, and optional terminal-native progress state updates.

## Important APIs/Data Structures
- `Progress<'gctx>` is the public handle with enable/disable, tick, print, clear, and error-state methods.
- `ProgressStyle` selects `Percentage`, `Ratio`, or `Indeterminate` display behavior.
- Internal `State`, `Format`, `Throttle`, `TerminalIntegration`, `ProgressOutput`, and `StatusValue` structures manage rendering and terminal protocol output.

## Control Flow
- `Progress::with_style` decides whether progress is enabled based on Cargo config, quiet mode, `TERM=dumb`, and CI detection.
- `tick` respects `Throttle`: first render waits 500 ms to avoid flicker, later renders are limited to 100 ms intervals.
- `State::tick` marks completion when `cur == max`, formats the bar, and writes transient status output only if the rendered line changed.
- `Format::progress` computes the textual bar plus terminal progress-report state; `render` appends and ellipsizes the message using display width heuristics.
- `TerminalIntegration` emits OSC progress states when supported and switches to an error variant after `indicate_error`.

## Dependencies
- Uses `GlobalContext`, `cargo_util_terminal::Shell`, `Verbosity`, `cargo_util::is_ci`, `anstyle_progress::TermProgress`, and `unicode_width`.

## Integration Points
- Re-exported from `util/mod.rs`.
- Suitable for download, build, and other long-running CLI tasks.
- Terminal integration state can inform shells or terminal emulators that support progress reporting.

## Risks
- Width handling is heuristic and intentionally approximate.
- Progress rendering is shell-stateful; misuse around other terminal output can cause visual glitches.
- The delayed first render means very short operations intentionally show nothing.

## Test/Build Signals
This file has strong local tests for ratio and percentage rendering, truncation behavior, short-width suppression, and terminal integration/error-state output.
