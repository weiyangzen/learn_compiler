# Research: sources/cargo/src/cargo/sources/git/source.rs

## Purpose
`source.rs` implements `GitSource`, Cargo's `Source` backend for git dependencies. It resolves a git URL plus reference into a locked commit, maintains Cargo's shared git database and per-revision checkout cache under `$CARGO_HOME/git`, and exposes packages discovered inside the checkout through `RecursivePathSource`.

## Important APIs/data structures
- `GitSource<'gctx>` stores:
  - `remote: GitRemote`
  - `locked_rev: RefCell<Revision>`
  - `source_id: RefCell<SourceId>`
  - `path_source: RefCell<Option<RecursivePathSource>>`
  - `short_id` for checkout directory naming
  - `ident` for cache directory naming
  - `gctx` and `quiet`
- `Revision` is an internal state machine:
  - `Deferred(GitReference)` before an exact commit is known
  - `Locked(git2::Oid)` after resolution
- Constructors:
  - `new(source_id, gctx)`
  - `new_for_submodule(source_id, fetch_url, gctx)` for non-WHATWG submodule URLs
- Operational methods:
  - `read_packages`
  - `fetch_db`
  - `update`
  - `mark_used`
- Helpers `ident` and `ident_shallow` derive stable cache directory names from canonicalized URLs.

## Control flow
Construction initializes the remote URL and chooses an initial `Revision`: either a precise commit from the `SourceId` or a deferred manifest reference. `read_packages` forces `update` when no checkout has been materialized yet.

`fetch_db` is the key resolution stage. It opens the shared git database if it exists and then:
- reuses it immediately if the requested locked commit is already present,
- resolves a deferred ref locally when offline and the DB exists,
- otherwise fetches/updates the database through `GitRemote::checkout`, unless offline mode forbids network access.

`update` ensures the git cache root exists and is excluded from indexing/backups, calls `fetch_db`, computes a short commit ID, copies the resolved commit from the shared DB into a checkout cache path, and wraps that checkout path in a `RecursivePathSource`. It then rewrites the `source_id` to include the precise commit, records the short ID and locked revision, loads packages from the checkout, and marks the checkout as used for global cache tracking.

As a `Source`, `GitSource` proxies `query` and `download` to the loaded `RecursivePathSource`, reports `supports_checksums = false` and `requires_precise = true`, and fingerprints packages using the locked commit hash.

## Dependencies
- Git helpers from `git/utils.rs`: `GitRemote`, `GitDatabase`, `rev_to_oid`.
- Package discovery via `RecursivePathSource`.
- Core cache tracking and cache-locking infrastructure.
- Filesystem exclusion helper `exclude_from_backups_and_indexing`.
- `git2` object IDs and Cargo `SourceId`/`GitReference`.

## Integration points
- `SourceId::load` ultimately instantiates this type for git dependencies.
- Submodule handling in `git/utils.rs` creates nested `GitSource` instances through `new_for_submodule`.
- Cargo global cache accounting records checkout usage via `mark_used`.
- Precise revisions propagated here feed lockfile stability and downstream source replacement safety checks.

## Risks
- Offline mode can only work when the required ref or commit is already resolvable from the local git DB.
- The cache layout depends on canonical URL hashing and shallow/non-shallow suffixing; mismatches would fragment cache reuse.
- `requires_precise = true` means higher-level replacement flows must already have precise lockfile information.
- Package discovery inherits `RecursivePathSource` behavior, including duplicate-package warnings and broad repository scanning.

## Test/build signals
This file includes unit tests for `ident`, covering path extraction, empty-path handling, trailing-slash normalization, GitHub case normalization, `.git` suffix stripping, and protocol canonicalization. The rest of the behavior is exercised indirectly through Cargo git dependency flows.
