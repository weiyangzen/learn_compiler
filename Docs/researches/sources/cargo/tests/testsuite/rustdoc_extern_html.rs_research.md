# Research: sources/cargo/tests/testsuite/rustdoc_extern_html.rs

## Purpose
This file tests Cargo’s unstable rustdoc extern-map support (`-Zrustdoc-map`), which injects `--extern-html-root-url` flags so generated docs can link dependency types to external documentation sites such as docs.rs or custom registry URLs.

## Important APIs/data structures
- `basic_project() -> Project`: local helper that publishes a crate `bar` and creates a project whose docs reference `bar::Straw`.
- `registry::Package` and `registry::alt_init()/RegistryBuilder`: synthetic registry infrastructure for crates.io, alternate registries, and sparse registry scenarios.
- `.cargo/config.toml` `[doc.extern-map]` and `[doc.extern-map.registries]`: the configuration surfaces under test.
- `p.read_file("target/doc/foo/fn....html")`: direct HTML inspection used to verify generated hyperlinks, not just command-line flags.
- `masquerade_as_nightly_cargo(&["rustdoc-map"])`: required to activate the unstable feature.

## Control flow
- The stable-channel guard test first proves that `cargo doc --no-deps` does not inject extern HTML mappings unless `-Zrustdoc-map` is present.
- `simple` is the base happy path: Cargo should add a mapping for `bar` pointing at `https://docs.rs/bar/1.0.0/`, and the generated HTML should link to that external type page.
- `std_docs` is currently ignored, but its structure shows intended support for mapping `std` either to local installed docs or a custom remote base URL.
- Subsequent tests explore name-translation cases: renamed dependencies, libraries whose crate name differs from the package name, and alternate registries where the URL template is based on `{pkg_name}` and `{version}`.
- `multiple_versions` documents a known limitation: when two versions of the same package name appear and rustdoc lacks rename-aware matching, Cargo emits duplicate `--extern-html-root-url` entries and rustdoc uses the last one.
- `rebuilds_when_changing` confirms that changing extern-map config invalidates the doc unit and forces a rerun with updated URLs.
- `alt_sparse_registry` duplicates the alternate-registry checks for sparse HTTP index mode.
- The final test ensures repeated occurrences of the same dependency in the dependency tree do not cause duplicate extern-html-root-url entries.

## Dependencies
- Internal prelude and project helpers.
- `cargo_test_support::registry` for alternate registry and sparse-index setup.
- `cargo_test_support::paths` and `cargo_util::is_ci()` in the ignored std-docs scenario.

## Integration points
- Cargo doc planning with the unstable `-Zrustdoc-map` feature.
- Registry metadata to documentation URL mapping, including crates.io defaults and alternate registry templates.
- Dependency renaming and lib-name resolution between Cargo metadata and rustdoc crate identifiers.
- Doc fingerprinting/rebuild triggers when `.cargo/config.toml` extern-map settings change.
- HTML output generation, since final verification is based on rendered hyperlink targets.

## Risks
- The feature is unstable and closely tied to rustdoc’s current `--extern-html-root-url` interface.
- Known broken behavior around duplicate package names/versions is codified here; improving it will require test updates rather than indicating a regression.
- External-link verification is brittle if docs.rs URL conventions or emitted HTML structure change.
- The ignored std-docs test shows dependence on local toolchain components and CI environment shape.

## Test/build signals
- Command-line assertions look for exact `--extern-html-root-url crate=url` fragments in rustdoc invocations.
- Rendered HTML assertions on `fn.*.html` pages confirm end-user link destinations, which is stronger than checking flags alone.
- Rebuild behavior is signaled by repeated `[RUNNING] \`rustdoc ...\`` after config changes.
- Deduplication is checked by asserting the absence of duplicated `baz=` mappings in stderr.
