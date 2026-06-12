# Research: sources/gcc/gcc/rust/checks/errors/privacy/rust-privacy-check.cc

## Purpose
This file coordinates the Rust privacy pass. It resolves visibilities, validates `pub(restricted)` usage, reports privacy violations, computes reachability, and aborts further work if prior errors were seen.

## Important APIs/Data Structures
- `Resolver::resolve(HIR::Crate&)` is the only exported operation.
- Creates `PrivacyContext`, obtains global mappings, immutable name resolution, and type-check context.
- Invokes `VisibilityResolver`, `PubRestrictedVisitor`, `PrivacyReporter`, and `ReachabilityVisitor`.

## Control Flow
- Visibility resolution runs first to populate `Mappings` with `ModuleVisibility`.
- Restricted-visibility validation runs next.
- PrivacyReporter traverses the crate and emits direct usage/type privacy errors.
- Reachability is then computed for visible items only.
- If `saw_errors()` is already true, the function returns early after the reachability loop setup.

## Dependencies
- Depends on HIR mapping/type-check infrastructure, name resolution context, and the privacy sub-visitors.

## Integration Points
- This is the top-level entry point declared in `rust-privacy-check.h`.
- `Analysis::Mappings` serves as the shared state channel between the privacy subpasses.

## Risks
- The sequencing assumes every later phase sees fully resolved visibilities.
- Reachability is computed but not obviously consumed in this file, so downstream dependence must remain consistent.
- Several subpasses have visible TODOs and incomplete coverage.

## Test/Build Signals
- End-to-end privacy diagnostics are the main signal.
- The `extern bool saw_errors(void)` dependency implies broader compiler diagnostic state participates in pass control.
