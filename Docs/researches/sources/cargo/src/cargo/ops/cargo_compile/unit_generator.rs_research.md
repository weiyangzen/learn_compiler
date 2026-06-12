# Research: sources/cargo/src/cargo/ops/cargo_compile/unit_generator.rs

## Purpose
This module converts package selection plus target filters into root `Unit`s for Cargo's compilation graph. It is the policy layer that decides which targets are built, tested, bench-compiled, documented, or scraped for docs before dependency expansion happens.

## Important APIs/Data Structures
- `UnitGenerator<'a, 'gctx>` packages all context needed to derive root units: workspace, selected packages, compile filter, target metadata, resolve state, resolved features, profiles, interner, and dev-unit policy.
- `Proposal<'a>` is an intermediate target candidate containing a package, a target, whether missing required features should be fatal, and the intended `CompileMode`.
- `new_units` converts one target proposal into one or more interned `Unit`s, accounting for requested compile kinds, profile selection, host-vs-target rules, proc macros, and test-specific profile handling.
- `generate_root_units` is the main public entry point; `generate_scrape_units` is the docscrape-specific counterpart.
- Helper flows include `filter_default_targets`, `find_named_targets`, `list_rule_targets`, `create_proposals`, `create_docscrape_proposals`, `validate_required_features`, `proposals_to_units`, and `to_compile_mode`.

## Control Flow
The generator works in two phases: proposal creation and proposal realization. Proposal creation decides which targets conceptually belong in the command. Proposal realization validates required features and interns concrete `Unit`s.

`create_proposals` branches on `CompileFilter`. In `Default` mode, it uses `filter_default_targets` to emulate Cargo's command-specific implicit target set: bins/libs for build/check, tested targets plus examples for test, benched targets for bench, and documented lib/bin targets for doc. It also adds a doctest proposal for a doctestable library during `cargo test`.

In `Only` mode, it processes explicit target filters. Libraries are handled first with special doctest warnings for unsupported crate types. Bins/examples/tests/benches are expanded through `list_rule_targets`, which in turn uses `find_named_targets` for exact or globbed target names. If nothing matches, `find_named_targets` constructs detailed diagnostics, including package-scoped context, edit-distance suggestions, and available targets from other packages.

`create_docscrape_proposals` is a specialized branch for rustdoc example scraping. It determines whether scraping example targets is safe without unexpectedly requiring dev-dependencies, selects packages whose documented units need scraping, filters targets by `doc_scrape_examples` policy, and warns when examples are skipped because they would introduce dev-dependency requirements.

`proposals_to_units` performs feature gating. For each proposal, it validates `required-features` syntax, computes available features through `resolve_all_features`, and either interns units, silently skips feature-filterable targets, or errors if an explicitly requested target is unavailable without additional features. It also warns if target filters result in a no-op build.

`new_units` then maps one accepted target into one or more concrete units by compile kind. It applies special `UnitFor` selection for tests and host tools, pulls resolved features for the package, normalizes host compile kinds through manifest defaults or forced target kinds, and interns the resulting units with rustflags/rustdocflags and link overrides from `RustcTargetData`.

## Dependencies
- Uses Cargo compiler types including `Unit`, `CompileKind`, `CompileMode`, `Profiles`, `UnitFor`, `RustcTargetData`, and `UnitInterner`.
- Depends on workspace/resolve data, package summaries, dependency kinds, and feature resolution.
- Relies on `CompileFilter`/`FilterRule` from the neighboring filter module and `build_glob` from the packages module.
- Uses shell warnings/errors and edit-distance suggestions for target-selection diagnostics.

## Integration Points
- Called from `cargo_compile/mod.rs` before `build_unit_dependencies`; its output defines the roots of the entire unit graph.
- `generate_scrape_units` feeds rustdoc's docscrape pipeline when unstable support is enabled.
- Required-feature validation coordinates with target metadata and resolver feature activation, so target availability reflects actual resolved dependencies.

## Risks
- This module codifies command semantics, so small changes can alter which targets Cargo builds by default.
- Feature availability for `required-features` depends on `resolve_all_features`, including dependency feature namespaces; if that helper drifts from resolver behavior, targets may be incorrectly built or skipped.
- Docscrape policy intentionally balances behavior compatibility against richer documentation; changing the safety conditions could make `cargo doc` start failing for projects with broken dev-dependencies.
- Named-target diagnostics inspect other packages in the workspace for suggestions, which is user-friendly but adds more policy and potential performance cost to error paths.

## Test/Build Signals
- Strong signals include deterministic errors for missing explicit targets, warnings for invalid `required-features`, warnings for unsupported doctests, and no-op warnings when target filters match nothing.
- Unit ordering is explicitly stabilized before returning, which is an important testability affordance.
- The file has no inline tests, but the code is structured around many CLI-visible behaviors that are natural integration-test targets for `cargo build`, `cargo test`, `cargo bench`, `cargo doc`, and `cargo run`.
