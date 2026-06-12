# Research: sources/cargo/src/cargo/diagnostics/rules/im_a_teapot.rs

## Purpose
This file implements an unstable, test-only lint that reports the presence of `package.im-a-teapot`. It exists to exercise lint infrastructure rather than to enforce real Cargo policy.

## Important APIs/Data Structures
- Static `LINT` uses the hidden `TEST_DUMMY_UNSTABLE` group and `Feature::test_dummy_unstable()` as its gate.
- `lint_package` is the sole callback and checks `manifest.normalized_toml().package().im_a_teapot`.

## Control Flow
If the package manifest contains `im_a_teapot`, the rule builds a primary diagnostic with a span on `package.im-a-teapot`, adds the emitted-source note, records the lint severity, and prints the report. If the field is absent, it exits immediately.

## Dependencies
It depends on `Feature`, `Workspace`/`Package`, diagnostics helpers, and cargo-util-terminal report primitives.

## Integration Points
The rule appears in `PARSE_PASS_RULES` and `LINTS`, but because its feature gate and docs are test-oriented, it mainly serves registry, feature-gate, and diagnostics test coverage.

## Risks
The file has little product risk, but it is important infrastructure risk: breaking it can hide regressions in unstable lint gating, hidden groups, or registry synchronization tests.

## Test/Build Signals
Its metadata explicitly says it is for testing. The primary signal is whether test suites exercising unstable lint machinery still compile and report this dummy lint correctly.
