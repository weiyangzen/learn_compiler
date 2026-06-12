# Research: sources/cargo/src/cargo/core/source_id.rs

## Purpose

This file defines `SourceId`, Cargo's canonical identifier for a package source. It models where package code comes from across git, registries, sparse registries, paths, local registries, and directories, and it provides the equality, hashing, display, serialization, and source-loading behavior that package identity and lockfile encoding depend on.

## Important APIs and Data Structures

- `SourceId`: lightweight copyable handle around an interned `SourceIdInner`.
- `SourceIdInner`: stores `url`, `canonical_url`, `kind`, optional `precise` info, and optional registry key metadata.
- `Precise`: refinement data for locked registry versions, update requests, and git URL fragments.
- `KeyOf`: tracks whether a registry key came from `[registries]` or `[source]`.
- Factory APIs:
  - `from_url`
  - `for_path`
  - `for_manifest_path`
  - `for_git`
  - `for_registry`
  - `for_alt_registry`
  - `for_source_replacement_registry`
  - `for_local_registry`
  - `for_directory`
  - `crates_io`, `crates_io_maybe_sparse_http`, `alt_registry`
- Mutation/view APIs:
  - `as_url`, `as_encoded_url`
  - `with_git_precise`, `with_locked_precise`, `with_precise_from`, `without_precise`
  - `with_precise_registry_version`, `precise_registry_version`, `precise_git_fragment`
  - `stable_hash`, `full_eq`, `full_hash`
  - many source-kind predicates and display helpers
- `SourceIdAsUrl`: display wrapper for source-URL serialization.

## Control Flow

Creation flows through `SourceId::new`, which computes a `CanonicalUrl`, validates sparse-registry formatting, and interns the resulting `SourceIdInner` in the global `SOURCE_ID_CACHE`. Interning makes repeated `SourceId` values cheap to clone and enables pointer-identity fast paths.

`from_url` parses Cargo's source URL syntax:

- `git+...` extracts query-based `GitReference`, stores the fragment as precise git data, strips query/fragment from the base URL, and builds a git source.
- `registry+...` and `sparse+...` create registry sources and mark them with locked precise state.
- `path+...` creates a path source.

`load` dispatches on `SourceKind` to construct the runtime `Source` implementation (`GitSource`, `PathSource`, `RegistrySource`, or `DirectorySource`). Path sources explicitly reject single-file embedded packages as dependencies.

Equality and hashing have two layers:

- `SourceId` equality/order/hash ignore registry display keys and usually ignore `precise`, using `kind` plus canonical URL as logical identity.
- `SourceIdInner` hashing/equality for interning include `precise`, because different precise values should intern distinctly.

`stable_hash` is the filesystem-facing hash used for Cargo cache folder names. It preserves stable hashing for registries/git URLs and strips the workspace prefix from path sources to improve reproducibility across checkout locations.

Display/serialization paths:

- `Display for SourceId` emits human-oriented descriptions.
- `SourceIdAsUrl` emits round-trippable source URLs.
- serde serialization stores `None` for path sources and URL strings for non-path sources.

## Dependencies

- Uses `GitReference`, `PackageId`, and `SourceKind` from Cargo core.
- Depends on source implementations in `crate::sources`.
- Uses `CanonicalUrl`, `IntoUrl`, `GlobalContext`, and config access helpers.
- Uses `Url` from the `url` crate and `serde` for lockfile/config serialization.
- Uses a global `OnceLock<Mutex<HashSet<&'static SourceIdInner>>>` for interning.

## Integration Points

- `PackageId` identity includes `SourceId`, so this file sits on Cargo's package-identity boundary.
- `resolver/types.rs` includes `SourceId` inside `ActivationsKey`, meaning source identity influences semver-compatibility buckets during resolution.
- Lockfile encoding/decoding uses `Serialize`, `Deserialize`, `as_url`, and `from_url`.
- Registry selection helpers (`crates_io`, `alt_registry`, sparse registry support) integrate directly with global Cargo configuration.

## Risks

- Equality intentionally ignores some metadata that interning preserves, which is correct but subtle; maintainers must not assume `full_eq` and `==` mean the same thing.
- Stable hash changes are operationally expensive because they force redownload/reindex behavior for users; the tests explicitly freeze known outputs.
- Path hashing is only workspace-relative when possible, so absolute-path differences still matter across platforms and non-nested workspaces.
- Sparse-registry handling depends on the `sparse+` prefix remaining present in serialized URLs.
- A global mutex-protected interning cache is simple and effective, but it is process-global state and relies on careful uniqueness semantics in `SourceIdInner::hash`/`eq`.

## Test/Build Signals

- The local test module covers:
  - git source equality normalization,
  - stable hash snapshots for many source kinds,
  - serde round-tripping for sparse registries,
  - git-reference URL encoding round-tripping.
- Comments around `test_stable_hash` treat hash stability as a cross-version compatibility contract, not an implementation detail.
- There is a test-only environment override for crates.io URL detection, signaling controlled support for compatibility testing.
