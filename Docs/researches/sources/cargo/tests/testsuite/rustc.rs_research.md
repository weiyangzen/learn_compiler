# Research: sources/cargo/tests/testsuite/rustc.rs

## Purpose
This file validates the `cargo rustc` command as Cargo’s low-level escape hatch for passing custom arguments directly to `rustc`. It checks target filtering rules, crate-type overrides, package selection, fingerprint invalidation, `--print cfg` passthrough, and precedence between Cargo-generated flags, `cargo rustc` arguments, and ambient `RUSTFLAGS`.

## Important APIs/data structures
- `project()`: builds single-target and multi-target package layouts used to test selection rules.
- `basic_manifest`, `basic_bin_manifest`, `basic_lib_manifest`: concise manifest helpers for common package shapes.
- `target_spec_json()`: generates a custom target spec used by the unstable `--print cfg` test.
- `p.cargo("rustc ...")`: the command surface under test, especially with `--` separating Cargo options from raw rustc flags.
- `str![[...]]`: output matcher for exact rustc invocation lines.

## Control flow
- Initial tests verify the happy path: compiling only the library, compiling a specific bin, and forwarding trailing rustc flags to exactly one selected target.
- Several early failures define the command’s main invariant: extra rustc args or crate-type overrides can only be applied when Cargo can identify a single target. Multi-bin, multi-example, and “all binaries” cases are rejected with explicit guidance.
- The middle portion checks target categories and package scoping: tests, dependencies, `--all-targets`, bad bin names, multiple packages, and forbidden glob patterns on `-p`.
- Crate-type tests distinguish valid override targets (libraries and example libraries) from invalid ones (binaries/tests/benches), and they verify duplicate crate-type inputs do not destabilize the build.
- Fingerprint tests run the same command multiple times to show that custom `cargo rustc` args participate in cache keys; changing or removing them forces recompilation.
- The `rustc_test_with_implicit_bin` case ensures a targeted test gets custom rustc args while the implicit binary build does not inherit them.
- The final block covers unstable `--print cfg`, including multiple targets, config-sourced target rustflags, custom targets from `.cargo/config.toml`, and precedence between Cargo’s own flags, `cargo rustc`’s explicit `--` args, and `RUSTFLAGS`.

## Dependencies
- Internal prelude and snapshot helpers.
- `cargo_test_support` manifest helpers and custom target-spec helper.
- Nightly masquerading for unstable `print` behavior and custom-target handling.

## Integration points
- Cargo target-selection machinery across libs, bins, examples, tests, and workspace packages.
- `cargo rustc` CLI parsing, especially the `--` handoff boundary.
- Rustc invocation assembly, including `--crate-type`, `--print cfg`, profile flags, and dependency `--extern` wiring.
- Fingerprinting and incremental freshness logic.
- Config/env rustflags precedence relative to explicit `cargo rustc` arguments.

## Risks
- Because the suite snapshots full rustc command lines, internal flag ordering changes can create noisy failures.
- Single-target restrictions are central behavior; accidental broadening or narrowing of target inference will break many tests.
- The precedence test encodes nuanced layering between profile defaults, explicit rustc flags, and `RUSTFLAGS`, which is easy to regress in refactors.
- `--print cfg` behavior depends on nightly/unreleased plumbing and may shift with rustc interface changes.
- Duplicate crate-type handling is subtle: deduplication must preserve fingerprint stability without altering invocation semantics.

## Test/build signals
- The strongest signals are `[RUNNING] \`rustc ...\`` snapshots showing exactly which target received custom flags.
- Error cases validate exit status and explanatory diagnostics for unsupported multi-target usage.
- Freshness vs recompilation is asserted through `[FRESH]` versus `[COMPILING]` after command changes.
- `--print cfg` tests use stdout content, not build artifacts, to confirm passthrough and target-specific cfg computation.
- Package/dependency selection cases combine lock/update output with rustc command assertions to prove Cargo chose the intended unit graph.
