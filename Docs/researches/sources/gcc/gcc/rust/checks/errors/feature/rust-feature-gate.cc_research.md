# Research: sources/gcc/gcc/rust/checks/errors/feature/rust-feature-gate.cc

## Purpose
This file implements AST-level feature gating. It checks unstable language and library features against the crate's enabled feature set and emits diagnostics for unsupported uses.

## Important APIs/Data Structures
- `FeatureGate::check(AST::Crate&)` drains `EarlyFeatureGateStore`, then traverses the crate.
- `gate(...)` is the central diagnostic helper that consults `CrateFeatures`.
- Helper routines check special attributes: `check_no_core_attribute`, `check_rustc_attri`, `check_may_dangle_attribute`, `check_lang_item_attribute`, and `note_stability_attribute`.
- `defined_lib_features` records library feature names observed via stability attributes.

## Control Flow
- Before crate traversal, deferred early-gate errors are replayed from `EarlyFeatureGateStore`.
- `visit(AST::Crate&)` validates unknown library features after a full traversal and checks certain crate attributes directly.
- Specific AST nodes trigger feature gates: extern intrinsic ABIs, negative impls, auto traits, `box` expressions, raw borrows, exclusive range patterns, lang items, compiler-builtins, and more.
- `note_stability_attribute` scans token-tree attribute inputs to discover stable/unstable library feature declarations for later validation.

## Dependencies
- Uses AST classes, ABI parsing, attribute value constants, `Feature`, and `EarlyFeatureGateStore`.
- Emits `E0658` and related diagnostics through `rust_error_at`.

## Integration Points
- Consumes `CrateFeatures` produced by `FeatureCollector`.
- Acts after parsing but before later semantic phases that assume gated constructs are either accepted or diagnosed.

## Risks
- Several comments note incomplete visiting coverage, especially for `ExternalTypeItem` and `UseTreeGlob`.
- Library-feature validation is partly heuristic and treats `libc`/`test` specially.
- Stability metadata parsing assumes a narrow attribute-input structure.

## Test/Build Signals
- Diagnostics include upstream issue links when available, which is a direct signal that feature metadata is wired correctly.
- Feature-gating regression tests are the expected verification path for each visitor override.
