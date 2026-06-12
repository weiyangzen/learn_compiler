# Research: sources/cargo/crates/cargo-platform/examples/matches.rs

## Purpose
Demonstrates how to obtain the current host target and cfg set from `rustc`, parse example platform expressions, and evaluate them with `cargo_platform::Platform::matches`.

## Important APIs/Data Structures
- `Platform::from_str` parses either named triples or `cfg(...)` expressions.
- `Cfg::from_str` parses individual `rustc --print=cfg` lines into structured values.
- `EXAMPLES` is a static slice of representative platform expressions.

## Control Flow
- `main` calls `get_target()` and `get_cfgs()` by spawning `rustc`.
- It prints the host triple and each cfg value.
- It then builds a list containing the canned `EXAMPLES` plus the actual host target string, parses each into `Platform`, and prints whether it matches the current host/cfg set.
- `get_target` scans `rustc -Vv` output for the `host: ` line and panics if missing.
- `get_cfgs` maps each line of `rustc --print=cfg` through `Cfg::from_str`, panicking on parse failure.

## Dependencies
- `cargo_platform::{Cfg, Platform}`
- `std::process::Command`
- `std::str::FromStr`

## Integration Points
- Serves as executable documentation for [src/lib.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/lib.rs) and [src/cfg.rs](/home/sansha-2/Github/learn_compiler/sources/cargo/crates/cargo-platform/src/cfg.rs).
- Depends on the local `rustc` binary and its output format.

## Risks
- Assumes `rustc` is on `PATH` and that `-Vv` and `--print=cfg` output remain compatible.
- Uses `unwrap`/`panic!` throughout, so it is documentation-oriented rather than resilient.

## Test/Build Signals
- The file is compiled as an example target by Cargo, so API drift in `cargo-platform` will surface during example builds.
- Runtime success is a smoke test that parsing round-trips against current `rustc` output.
