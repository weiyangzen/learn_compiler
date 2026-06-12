# Research: sources/cargo/src/bin/cargo/commands/run.rs

## Purpose
This file implements `cargo run` and the unstable manifest-script execution path used when the “subcommand” looks like a Rust source file or manifest-backed script.

## Important APIs/data structures
The core APIs are `cli()`, `exec`, `is_manifest_command`, `exec_manifest_command`, `suggested_script`, and `to_run_error`. Important structures include `CompileFilter`, `Packages`, `Workspace`, and `ProcessError`.

## Control flow
Normal `exec` loads the workspace, builds compile options, rejects glob package specs, infers a default binary filter when no explicit `--bin`/`--example` is given, and calls `ops::run`. The manifest-command path validates `-Zscript`, resolves a manifest from the provided path, re-roots `GlobalContext`, creates a workspace, and then runs it through generic compile/run machinery with tailored error shaping and suggestions.

## Dependencies
This file depends on `cargo::ops`, workspace loading, restricted-name/glob helpers, process-error handling, directory scanning for script suggestions, and verbosity-aware CLI error construction.

## Integration points
It integrates with package selection, target filtering, manifest-root discovery, unstable script support, and CLI dispatch from `cli.rs`. The manifest-command helpers are particularly important because they interact with external-command ambiguity and `-Zscript` stabilization plans.

## Risks
This file carries subtle behavior: default-run inference, package-glob rejection, manifest-command ambiguity, and error-code propagation from child processes. Re-rooting Cargo based on a script’s parent directory is also a sensitive integration step because it changes config discovery and workspace context.

## Test/build signals
There are no inline tests, but the file contains explicit guidance comments and detailed error shaping, which suggests behavioral compatibility is important. Build/runtime validation centers on correct filter inference and faithful propagation of child-process exit codes.
