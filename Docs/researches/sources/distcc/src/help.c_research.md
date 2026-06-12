# Research: sources/distcc/src/help.c

## Purpose
- Implements user-visible version/help reporting for distcc.

## Important APIs/Data Structures
- Functions visible in this file are `dcc_trace_version` and `dcc_show_version`.
- No custom structs are introduced; the file is focused on formatted output.
- Uses compile-time metadata such as `PACKAGE_VERSION`, `GNU_HOST`, and build date/time macros.

## Control Flow
- `dcc_trace_version` logs a compact version/build string through the trace subsystem.
- `dcc_show_version` prints a fuller human-facing version banner and capability notes.
- There is no complicated branching beyond feature-dependent text.

## Dependencies
- Depends on `distcc.h` and tracing support.
- The visible output is tied to preprocessor-provided package metadata and optional compression/auth features.

## Integration Points
- Called by top-level CLI entry points when the user requests `--version` or related diagnostics.
- Also supports internal logging by giving a standardized version string.

## Risks
- Build timestamp reporting can become misleading in incremental builds, as the comments already note.
- Help/version text can drift from actual compiled capabilities if feature-conditionals are not maintained carefully.

## Test/Build Signals
- Simple presentation layer, but a high-visibility one.
- Good candidate for snapshot-style output tests in packaging or release builds.
