# Research: sources/gcc/gcc/sarif-replay.cc

## Purpose
This file implements the `sarif-replay` command-line tool, which re-emits diagnostics captured in SARIF files as GCC-style diagnostics. It is effectively a playback wrapper around `libsarifreplay` and `libgdiagnostics`.

## Important APIs/data structures
- `set_defaults(replay_options&)` initializes default replay behavior.
- `struct options` groups:
  - `replay_options m_replay_opts`
  - `std::vector<const char *> m_sarif_filenames`
  - `std::vector<std::string> m_extra_output_specs`
- `print_version`, `print_usage`, `str_starts_with`, `parse_options`, and `get_progname` form the CLI support layer.
- `main` drives option parsing, diagnostic-manager setup, per-file replay, and exit-status aggregation.

## Control flow
- Startup derives `progname`, registers it with `xmalloc`, and creates a control `libgdiagnostics::manager` with a text sink on `stderr`.
- `parse_options` performs a linear scan of `argv`:
  - toggles replay flags for JSON comments, verbosity, echoing, and debugging physical locations,
  - captures extra output sinks from `-fdiagnostics-add-output=...`,
  - adjusts colorization mode,
  - handles `--usage` and `--version` as immediate exits,
  - reports unknown `-` options as diagnostics,
  - and treats non-option arguments as SARIF filenames.
- `main` rejects empty file lists, then iterates over each SARIF file:
  - optionally emits verbose "about to replay" and "finished replaying" notes,
  - builds a per-file playback diagnostics manager,
  - installs the primary text sink and any requested extra sinks,
  - calls `sarif_replay_path(...)`,
  - and counts nonzero results as failures.
- The final process exit code is the number of failed replay operations.

## Dependencies
- Includes GCC configuration and i18n headers plus `libgdiagnostics++.h` and `libsarifreplay.h`.
- Uses `replay_options`, `DIAGNOSTIC_COLORIZE_*`, `libgdiagnostics::manager`, `libgdiagnostics::text_sink`, and `sarif_replay_path`.

## Integration points
- Acts as a standalone tool layered on GCC's diagnostics infrastructure rather than a compiler pass.
- Shares option idioms with GCC diagnostics, particularly `-fdiagnostics-color` and `-fdiagnostics-add-output`.
- Delegates actual SARIF parsing and replay logic to `libsarifreplay`, while keeping user interaction and sink wiring local to this file.

## Risks
- `parse_options` exits immediately for `--usage` and `--version`, which simplifies control flow but makes the function non-pure and harder to reuse.
- Extra output sink creation aborts the whole run on the first sink-spec failure.
- The tool returns a count of failed files, so very large failure counts could exceed conventional small exit-code expectations on some environments.

## Test/build signals
- There are no local selftests.
- Build success requires both `libgdiagnostics` and `libsarifreplay` APIs to match the expectations in this file.
- Runtime validation signals are explicit: invalid options generate diagnostics, missing file arguments are rejected, and each per-file replay contributes directly to the process exit status.
