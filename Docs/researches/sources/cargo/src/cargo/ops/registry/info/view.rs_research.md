# Research: sources/cargo/src/cargo/ops/registry/info/view.rs

## Purpose
This file renders the human-facing output for `cargo info`. It formats package metadata, version provenance, features, and dependencies with terminal styling and verbosity-sensitive detail.

## Important APIs/Data Structures
- `pretty_view(package, summaries, suggest_cargo_tree_command, gctx)`: rendering entrypoint.
- `pretty_source`, `pretty_req`: formatting helpers for source IDs and version requirements.
- `pretty_features`, `resolve_features`: feature rendering pipeline.
- `pretty_deps`, `print_deps`: dependency rendering pipeline.
- `FeatureStatus`: local state enum distinguishing user-enabled, transitively enabled, and disabled items.

## Control Flow
- `pretty_view` pulls summary and metadata from the loaded `Package`.
- It prints a styled header with package name and optional keyword hyperlinks.
- It prints description, version, license, rust-version, documentation/homepage/repository links, and crates.io URL when applicable.
- It compares the current package version with `summaries` to show “latest” context and source provenance.
- It resolves the default activated feature set with `resolve_features`, then prints features and dependency sections.
- Dependency rendering is gated by shell verbosity: quiet/normal omit dependency lists; verbose prints normal and build dependencies.
- Optional dependencies are marked enabled when activated by resolved features or disabled otherwise.
- If requested, the renderer suggests a `cargo tree --invert` command for non-member packages.

## Dependencies
- Uses Cargo terminal styling primitives and shell verbosity.
- Reads package metadata and feature graphs from `Package`, `FeatureMap`, and `IndexSummary`.
- Depends on `pathdiff` for friendlier local source formatting.

## Integration Points
- Called only after `registry::info::mod` has selected a concrete package and fetched summaries.
- Reuses resolved feature semantics similar to Cargo’s manifest feature model, but only for presentation.
- Suggests `cargo tree` as a follow-on analysis tool, linking registry info and dependency introspection UX.

## Risks
- Feature activation display is a presentation-layer approximation built from resolved feature names and manifest feature definitions; if resolver semantics evolve, this view code must stay aligned.
- The output intentionally changes with verbosity, so tests must account for multiple rendering modes.
- Highlighting search terms and hyperlink behavior depends on shell capabilities and can vary across terminals.

## Test/Build Signals
- The primary signals are exact stdout formatting, styled sections, and suggestion notes.
- The file has explicit branches for unknown license/MSRV and latest-version annotations, which are natural rendering test cases.
- Verbosity gating is a clear behavior seam for snapshot or golden-output tests.
