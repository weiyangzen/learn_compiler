# Research: sources/cargo/src/cargo/ops/cargo_doc.rs

## Purpose
This module implements `cargo doc`. It delegates compilation to the shared compile pipeline, optionally merges cross-crate rustdoc information under an unstable flag, and reports or opens the generated documentation artifacts.

## Important APIs/Data Structures
- `OutputFormat` models rustdoc output format selection, currently `Html` or `Json`.
- `DocOptions` combines `open_result`, the chosen `output_format`, and underlying `CompileOptions`.
- `doc(ws, options)` is the main command entry point.
- `merge_cross_crate_info` finalizes rustdoc mergeable-info output across crates/targets when the unstable feature is enabled.
- `path_by_output_format` computes the expected generated file path for one root crate name and compile kind.

## Control Flow
`doc` starts by invoking `ops::compile`, so all package/feature/target selection is delegated to the normal build pipeline. If `rustdoc_mergeable_info` is enabled, it then calls `merge_cross_crate_info`.

After compilation, output handling branches by CLI mode. With `open_result`, it requires at least one generated root crate name, derives the single requested compile kind, computes the doc path, and opens it if the file exists. Without `open_result`, verbose mode prints every generated output path for every root crate and requested kind. Non-verbose mode prints only the first existing output and summarizes how many additional files were generated.

`merge_cross_crate_info` is a post-processing step over `compilation.rustdoc_fingerprints`. For each host or target kind, it computes build/artifact directories, acquires the correct locks (`open_ro_shared_create` on the build directory and `open_rw_exclusive_create` on the artifact directory), and skips clean fingerprints as `Fresh`. Dirty fingerprints trigger a rustdoc invocation with `-Zunstable-options --merge=finalize` and one `--include-parts-dir=` per input. It reports merge progress and a final elapsed-time message.

## Dependencies
- Reuses the shared compilation API and `Compilation` structure from the compile subsystem.
- Uses workspace path/layout helpers and compile kinds to map outputs and merge locations.
- Uses `ProcessBuilder` to invoke rustdoc directly for the merge-finalization step.
- Uses shell verbosity/status helpers and `util::open` for post-build UX.

## Integration Points
- `cargo doc` is mostly a specialization layer on top of `ops::compile`.
- The unstable merge step integrates with rustdoc fingerprinting and Cargo's build/artifact locking strategy.
- Output paths are derived from `Compilation.root_output`, tying this module closely to compiler output layout conventions.

## Risks
- Merge behavior is explicitly unstable and leaks layout details (`artifact-dir/doc`, parts dirs) into this command layer.
- `open_result` assumes the selected documentation artifact exists and only opens the first root crate name, so multi-root or partially missing output scenarios rely on compile-time filtering being correct.
- JSON-vs-HTML output path logic is centralized here; any rustdoc output layout change must stay synchronized.

## Test/Build Signals
- The command exposes strong signals through `Generated`, `Merging`, `Fresh`, and `Finished` status lines.
- `OutputFormat::from_str` provides explicit validation errors for unsupported formats.
- Lock acquisition and fingerprint dirtiness drive whether merge work runs, which is important integration behavior for build-system tests.
- No inline tests are present in this file; likely coverage comes from `cargo doc` command tests, especially around `--open`, verbosity, JSON output, and unstable mergeable-info flows.
