# Research: sources/cargo/crates/cargo-util/src/lib.rs
## Purpose
- Serves as the public façade for Cargo's general utility crate, re-exporting selected helpers and exposing the stable module layout.

## Important APIs/data structures
- Re-exports `read2`, `du`, `ProcessBuilder`, `ProcessError`, `exit_status_to_string`, `is_simple_exit_code`, and `Sha256`.
- Makes `paths` and `registry` public modules.
- Provides `is_ci()` to detect common CI environments via environment variables.

## Control flow
- There is little runtime logic beyond `is_ci`, which returns true when either `CI` or `TF_BUILD` is set.
- The rest of the file is module declarations and re-export wiring.

## Dependencies
- Depends on internal modules `du`, `paths`, `process_builder`, `process_error`, `read2`, `registry`, and `sha256`.

## Integration points
- Downstream Cargo code imports this crate through the re-exported utility functions instead of per-module paths.
- `is_ci()` is a policy hook that can influence logging, retries, or behavior in higher-level Cargo components.

## Risks
- Re-export changes ripple widely because this crate is a convenience entry point.
- CI detection is deliberately simple and may miss other CI providers or false-positive on manually set variables.

## Test/build signals
- No direct tests here.
- Build signal is structural: the module graph and public re-exports must stay in sync with the internal implementation files.
