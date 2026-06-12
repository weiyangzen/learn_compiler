# Research: sources/cargo/src/cargo/core/compiler/rustdoc.rs

## Purpose
This file contains rustdoc-specific command helpers that Cargo layers on top of the general compiler driver. Its main responsibilities are mapping dependencies to external documentation URLs, enabling JSON output, and modeling the `doc-scrape-examples` configuration and failure policy.

## Important APIs/data structures
- `RustdocExternMode`: `Local`, `Remote`, or arbitrary `Url(String)` for std docs.
- `RustdocExternMap`: config-backed mapping from registry names to documentation base URLs plus optional std mode.
- `add_root_urls(...)`: public helper that appends `--extern-html-root-url` flags.
- `add_output_format(...)`: enables `--output-format=json` for doc JSON output.
- `RustdocScrapeExamples`: tri-state config enum for example scraping.
- `BuildContext::scrape_units_have_dep_on(...)` and `BuildContext::unit_can_fail_for_docscraping(...)`: policy helpers for scrape-unit failure handling.

## Control flow
`add_root_urls` first checks the `-Zrustdoc-map` unstable gate. If enabled, it loads `doc.extern-map`, resolves configured registry names to index URLs, recursively traverses all linkable non-doc dependencies via `build_all_urls`, and emits a root URL argument for every matching registry dependency. It then handles std documentation separately: default remote behavior emits nothing, local mode converts the sysroot HTML directory into a `file://` URL if it exists, and custom mode uses the provided URL directly. Any use of these features turns on `-Zunstable-options`.

`build_all_urls` is recursive because rustdoc needs URLs for reexports several levels deep. It skips already-seen units, non-linkable targets, and doc-mode units, then tests each dependency's source ID against configured registries and formats a final URL using `{pkg_name}` and `{version}` substitutions.

The `BuildContext` extension methods use the unit graph to answer whether a unit participates in doc scraping and whether its failure may be suppressed. The suppression rule only applies when all associated scrape targets left `doc-scrape-examples` unset.

## Dependencies
- `BuildRunner`, `BuildContext`, `Unit`, `CompileKind`.
- Global configuration and registry lookup from `GlobalContext`.
- `url::Url`, `serde`, and Cargo source ID constants such as `CRATES_IO_REGISTRY`.

## Integration points
- Invoked by `prepare_rustdoc` in the main compiler module.
- Reads from `build_runner.unit_deps(unit)` and `BuildContext.unit_graph` to determine dependency URLs and scrape reverse edges.
- Couples Cargo config (`doc.extern-map`) with rustdoc unstable CLI flags.

## Risks
- The registry matching logic depends on source ID classification and registry URL lookup; misconfigured registry names only warn and silently skip URL generation.
- Recursive URL generation can miss cases if dependencies are non-linkable or already in doc mode, which is correct for current behavior but subtle for reexports.
- Local std docs mode depends on a specific sysroot layout; missing docs only produce a warning.
- The scrape failure policy is intentionally permissive only for `Unset`, which is easy to misread when debugging hidden failures.

## Test/build signals
- Defaulting crates.io to `https://docs.rs/` is explicit in both `Default` and custom deserialization.
- Warnings are emitted for undefined registries and missing local std docs.
- The presence of `-Zunstable-options`, `--extern-html-root-url`, and `--output-format=json` on the final command line is the primary integration signal.
