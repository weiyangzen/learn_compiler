# Research: sources/cargo/tests/testsuite/message_format.rs

## Purpose
This file tests the `--message-format` CLI flag. It validates illegal combinations, allowed JSON sub-option combinations, Cargo-rendered diagnostics versus machine JSON output, ANSI-rendered JSON diagnostics, doctest output in `short` mode, and forwarding of the unstable `diagnostic-unicode` JSON flag to rustc.

## Important APIs and Data Structures
Fixtures use `project()`, `basic_manifest`, `basic_lib_manifest`, and `str!` snapshots. The relevant data shapes are comma-separated `--message-format` values such as `json,json-render-diagnostics`, JSON-lines snapshots validated with `.is_json().against_jsonlines()`, and stderr pattern assertions that confirm whether Cargo or rustc renders the human-facing text.

## Control Flow
The suite begins by rejecting pairs of incompatible primary formats like `human,json` or `json,short`. It then enumerates accepted JSON combinations and moves into end-to-end behavior checks: one case confirms JSON artifacts on stdout plus Cargo-rendered errors on stderr, another checks short-format rendering, another proves ANSI escapes are preserved in rendered JSON output, and another checks doctest failures under `short`. The final nightly test ensures Cargo forwards `diagnostic-unicode` to rustc when `-Zrustc-unicode` is enabled.

## Dependencies
This file depends on the testsuite prelude, Cargo test support builders, and one nightly-only unstable flag. It is also coupled to rustc's JSON diagnostic protocol and doctest runner output.

## Integration Points
The tests cover the boundary between Cargo's own output layer and rustc/rustdoc message streams. They validate which side renders human diagnostics, how JSON events are combined with rendered text, and how unstable rustc JSON options are exposed through Cargo.

## Risks
Message-format behavior is user-facing and tooling-facing at the same time, so accidental changes here can break IDEs, wrappers, or scripts. Snapshot text is also sensitive to subtle diagnostic wording changes, especially in doctest failure output.

## Test/Build Signals
Signals include status-101 argument errors for invalid format combinations, valid command success for approved combinations, JSON-lines stdout snapshots for machine output, and stderr snapshots proving when Cargo renders diagnostics itself. The ANSI test uses escape-sequence presence as a coarse but robust signal.
