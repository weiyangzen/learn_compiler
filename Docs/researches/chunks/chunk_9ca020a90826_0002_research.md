# Chunk Research: chunk_9ca020a90826_0002

Source path: `sources/rust/src/tools/rust-analyzer/crates/project-model/test_data/ripgrep-metadata.json`
Line range: 7055-12816

## Scope

This chunk is the tail of a static Cargo metadata JSON fixture for the ripgrep workspace as consumed by rust-analyzer's `project-model` tests. It is data, not executable Rust code. The requested range starts inside the `regex-syntax 0.6.29` package record, continues through the remaining `packages` entries, lists `workspace_members`, contains the complete visible `resolve` graph, and closes the top-level metadata object with `target_directory`, `version`, `workspace_root`, and `metadata`.

The fixture models a ripgrep 13.0.0 workspace rooted at `$ROOT$ripgrep`, with path crates under `$ROOT$ripgrep/crates/*` and registry crates under `$ROOT$.cargo/registry/src/index.crates.io-6f17d22bba15001f/*`. In the full file, `packages` and `resolve.nodes` each contain 63 entries; this chunk contains the tail package records and the full resolver-node section. The chunk is used by `sources/rust/src/tools/rust-analyzer/crates/project-model/src/tests.rs` in `crate_graph_dedup`, where `load_workspace_from_metadata("ripgrep-metadata.json")` is converted to a crate graph and expected to produce 71 crate graph entries before being merged with another metadata fixture.

## APIs And Data Defined

The API surface is the Cargo metadata JSON schema shape that rust-analyzer parses through Cargo metadata types. The relevant fields exposed in this range are:

- `packages[]` records with `name`, `version`, `id`, licensing fields, `source`, `dependencies`, `targets`, `features`, `manifest_path`, arbitrary package `metadata`, publishing metadata, repository/documentation fields, `edition`, `links`, `default_run`, and `rust_version`.
- Package dependency entries with `name`, `source`, semver `req`, `kind`, `rename`, `optional`, `uses_default_features`, `features`, `target`, `registry`, and sometimes `path`.
- Target entries with `kind`, `crate_types`, `name`, `src_path`, `edition`, doc/doctest/test flags, and occasionally `required-features`.
- `workspace_members`, listing exactly ten ripgrep path packages.
- `resolve.nodes[]`, where each node maps a package `id` to resolved package-id dependencies, named `deps` entries, `dep_kinds`, and activated `features`.
- `resolve.root`, `target_directory`, `version`, `workspace_root`, and top-level `metadata`.

Visible package records in this chunk include:

- The end of `regex-syntax 0.6.29`, including unicode feature groups, registry manifest path, Rust 2018 edition, and no declared `rust_version`.
- Complete `regex-syntax 0.7.1`, with lib and bench targets, default `std` plus `unicode`, docs.rs metadata, Rust 2021 edition, and `rust_version` 1.60.0.
- Complete root package `ripgrep 13.0.0`, a path package with bin target `rg`, integration-test target, custom build target, feature aliases `pcre2` and `simd-accel`, Debian packaging metadata, and `rust_version` 1.65.
- Registry packages `ryu`, `same-file`, `serde`, `serde_derive`, `serde_json`, `strsim`, `syn`, `termcolor`, `textwrap`, `thread_local`, `unicode-ident`, `unicode-width`, `walkdir`, `winapi`, `winapi-i686-pc-windows-gnu`, `winapi-util`, and `winapi-x86_64-pc-windows-gnu`.
- A very large `winapi 0.3.9` feature map with many Windows module feature names, followed by docs.rs metadata and platform import helper packages.

The `workspace_members` array identifies these path packages:

- `globset 0.4.10`
- `grep 0.2.11`
- `grep-cli 0.1.7`
- `grep-matcher 0.1.6`
- `grep-pcre2 0.1.6`
- `grep-printer 0.1.7`
- `grep-searcher 0.1.11`
- `grep-regex 0.1.11`
- `ignore 0.4.20`
- `ripgrep 13.0.0`

## Control Flow

There is no runtime control flow in this JSON chunk. The only "flow" is the parser and model-building path in consumers:

1. Test code loads `ripgrep-metadata.json` as Cargo metadata.
2. `CargoWorkspace` construction interprets package records, targets, features, dependencies, `workspace_members`, and `resolve`.
3. Project-model conversion walks the workspace and resolver graph to build rust-analyzer crate graph nodes.
4. The `crate_graph_dedup` test asserts the ripgrep-derived crate graph size and then checks behavior when another metadata-derived graph is merged.

Within the data, the resolver graph determines traversal order semantically even though JSON array order is static. Each `resolve.nodes[]` entry names a package, its resolved dependency package IDs, dependency names as they should appear to Rust code after dash-to-underscore conversion or rename handling, dependency kind (`null`, `dev`, `build`), target cfg filters, and active feature set. Consumers must reconcile these resolver nodes with the richer `packages[]` package and target definitions.

## State And Data Effects

This chunk has no mutable state and performs no I/O itself. Its state effects are indirect: it drives how rust-analyzer test code constructs a synthetic Cargo workspace and crate graph.

Important modeled state includes:

- Active root: `resolve.root` is `ripgrep 13.0.0 (path+file:///$ROOT$ripgrep)`.
- Workspace root and target directory: `$ROOT$ripgrep` and `$ROOT$ripgrep/target`.
- Metadata version: top-level `version` is `1`.
- Path-vs-registry distinction: workspace and local crates have `source: null` and path-based IDs, while third-party crates use the crates.io registry source string.
- Activated features in `resolve.nodes`: for example `regex 1.8.1` has broad unicode and performance features, `serde 1.0.160` has `derive`, `alloc`, and `std`, `grep-printer` has serde/json/base64 features, `winapi` has selected console/file/process/std feature modules, and `ripgrep` itself has no active top-level features in the resolver node.
- Conditional dependency state: Windows-only dependencies appear through `target: "cfg(windows)"`, musl allocator activation appears on `jemallocator` in the root package dependency declarations as `cfg(all(target_env = "musl", target_pointer_width = "64"))`, and GNU import packages are target-specific under `winapi`.
- Build and dev dependency state: root `ripgrep` has normal, dev, and build dependencies in `packages[]`, while `resolve.nodes[]` records the resolved `dep_kinds` that rust-analyzer must classify correctly for crate graph construction.

The chunk also includes package-level documentation/test/build target flags that influence whether a target is represented as a crate, whether it is a build script/proc macro/test/bench/example/bin/lib, and which edition applies to a target.

## Dependencies

The chunk describes dependency relationships rather than importing code.

Key root and workspace dependencies visible in this range:

- `ripgrep 13.0.0` depends on registry crates `bstr`, `clap`, `lazy_static`, `log`, `regex`, `serde_json`, `termcolor`, dev-only `serde`, `serde_derive`, `walkdir`, build-time `clap` and `lazy_static`, conditional `jemallocator`, and path crates `grep` and `ignore`.
- `grep` resolves to `grep-cli`, `grep-matcher`, `grep-printer`, `grep-regex`, `grep-searcher`, `termcolor`, and dev-only `walkdir`.
- `grep-cli` resolves to CLI/platform helpers: `atty`, `bstr`, `globset`, `lazy_static`, `log`, `regex`, `same-file`, `termcolor`, and Windows-only `winapi-util`.
- `grep-printer` resolves to `base64`, `bstr`, `grep-matcher`, `grep-regex`, `grep-searcher`, `serde`, `serde_json`, and `termcolor`.
- `grep-regex` resolves to `aho-corasick 0.7.20`, `bstr`, `grep-matcher`, `log`, `regex`, `regex-syntax 0.6.29`, and `thread_local`.
- `grep-searcher` resolves to `bstr`, `bytecount`, `encoding_rs`, `encoding_rs_io`, `grep-matcher`, `grep-regex`, `log`, `memmap2` under resolver name `memmap`, and `regex`.
- `ignore` resolves to `crossbeam-channel`, `globset`, `lazy_static`, `log`, `memchr`, `regex`, `same-file`, `thread_local`, `walkdir`, and Windows-only `winapi-util`.

Key registry dependency chains visible in the resolver graph:

- `serde_json` resolves to `itoa`, `ryu`, and `serde`.
- `serde` resolves to `serde_derive` when derive is activated.
- `serde_derive` resolves to `proc-macro2`, `quote`, and `syn`.
- `syn` resolves to `proc-macro2`, `quote`, and `unicode-ident`.
- `regex` resolves to `aho-corasick 1.0.1`, `memchr`, and `regex-syntax 0.7.1`.
- Two `regex-syntax` versions are intentionally present: 0.6.29 for `grep-regex`, and 0.7.1 for `regex 1.8.1`.
- Two `aho-corasick` versions are intentionally present: 0.7.20 for `grep-regex`, and 1.0.1 for `regex 1.8.1`.
- `pcre2` resolves to `libc`, `log`, `pcre2-sys`, and `thread_local`; `pcre2-sys` resolves to `cc`, `libc`, and `pkg-config`.
- Windows terminal/file helpers resolve through `termcolor`, `same-file`, `walkdir`, and `winapi-util` into `winapi` and target-specific GNU import crates.

Direct local consumer:

- `sources/rust/src/tools/rust-analyzer/crates/project-model/src/tests.rs` references `ripgrep-metadata.json` in `crate_graph_dedup`.

## Risks And Invariants

- Package IDs are the primary join keys between `packages[]`, `workspace_members`, `resolve.nodes[]`, and `resolve.root`. Any change in the exact ID string, source string, version, or path changes graph identity.
- The fixture intentionally contains duplicate crate names at different versions (`aho-corasick`, `regex-syntax`) and multiple path packages with closely related names (`grep`, `grep-cli`, `grep-regex`, `grep-searcher`). Deduplication logic must distinguish package ID identity from crate display name.
- Resolver names use Rust dependency identifiers such as `same_file`, `proc_macro2`, `unicode_ident`, `grep_searcher`, and `winapi_util`, while package names often contain dashes. Consumers must preserve the package ID while using the correct dependency crate name.
- Dependency `kind` and `target` must not be flattened away. Dev dependencies, build dependencies, proc macro dependencies, and target-specific Windows/musl dependencies affect crate graph shape and cfg availability.
- The `ripgrep` package declares a conditional normal dependency on `jemallocator` for musl 64-bit targets; resolver data includes `jemallocator` and `jemalloc-sys` with activated background-thread features. Incorrect handling can add or omit allocator crates in tests.
- Package-level target arrays include tests, examples, benches, custom build scripts, proc macros, and libs. The project-model code must classify them without assuming every target is a library.
- The resolver graph is complete only when interpreted with package records from the whole JSON file. This chunk starts after many package records were already defined, but resolver nodes still reference them.
- `winapi` has a very large feature table. Hand-editing or partial parsing risks dropping feature names that may be used by dependency feature resolution even when most are inactive.
- The fixture uses `$ROOT$` placeholders rather than real absolute paths. Tests depend on loader normalization/substitution behavior; replacing them with local paths would make the fixture less portable.
- `metadata` fields may be arbitrary JSON objects, arrays, strings, or null. A parser must tolerate package-specific docs.rs, playground, and Debian metadata without treating it as project-model schema.

## Unresolved Cross-Chunk References

- Lines before 7055 contain the beginning of `regex-syntax 0.6.29`, including its package header, dependency list, and target list. This chunk starts at the feature map tail for that package.
- Earlier package records for crates such as `aho-corasick`, `bstr`, `globset`, `grep`, `grep-cli`, `grep-matcher`, `grep-pcre2`, `grep-printer`, `grep-regex`, `grep-searcher`, `ignore`, `jemalloc-sys`, `jemallocator`, `memmap2`, `pcre2`, `proc-macro2`, `quote`, and `regex` are outside this range, although their resolver nodes are visible here.
- The top-level opening object and the start of the `packages` array are outside this range, so schema-level context such as the very first package record must be recovered from earlier chunks.
- Semantic details of how `CargoWorkspace::new`, `load_workspace_from_metadata`, and `to_crate_graph` interpret this metadata live in Rust source files outside this JSON fixture.
- The expected crate graph count of 71 comes from the test consumer, not from a directly visible value in the JSON. The mapping from 63 packages to 71 crate graph entries depends on target expansion, build scripts, proc macros, and project-model rules outside this chunk.
