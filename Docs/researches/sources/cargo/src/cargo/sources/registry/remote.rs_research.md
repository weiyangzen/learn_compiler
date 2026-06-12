# Research: sources/cargo/src/cargo/sources/registry/remote.rs

## Purpose
This file implements the legacy git-backed remote registry backend. It stores the registry index as a local git repository, reads per-crate metadata from git objects instead of checked-out files, and uses the shared registry download logic for crate tarballs.

## Important APIs/Data Structures
- `RemoteRegistry<'gctx>` stores index/cache paths, source identity, git reference, repository/tree caches, current HEAD metadata, update flags, and quiet mode.
- It implements `RegistryData` for a git-backed index.
- Cached git objects include `repo: RefCell<Option<git2::Repository>>`, `tree: RefCell<Option<git2::Tree<'static>>>`, `head`, and `current_sha`.

## Control Flow
- `new` initializes paths and starts with lazy repository/tree state.
- `repo` opens or initializes the on-disk index repository under the global download lock.
- `head` resolves the configured git reference, and `tree` loads the HEAD tree object, caching it with a carefully scoped lifetime transmute.
- `update` only runs if `needs_update` is set and the source has not already been updated in this Cargo session; it validates HTTP configuration, resets cached git object state, shows status, and fetches the latest registry reference.
- `load` first performs any pending update, then checks whether the caller’s `index_version` matches either the whole-HEAD SHA used by older Cargo or the per-file blob hash used by newer Cargo.
- `load_helper` locates the package path in the git tree, returns `CacheValid` for matching blob IDs, or reads blob bytes into `LoadResponse::Data`.
- If a lookup fails before an update has been attempted, `load` marks the backend dirty, updates, and retries once.
- `config`, `download`, and `finish_download` are thin adapters on top of `load` and shared tarball download helpers.

## Dependencies
- Depends on Cargo’s git support modules, especially `git::fetch`, `resolve_ref`, and `RemoteKind::Registry`.
- Uses `RegistryData`, `RegistryConfig`, `LoadResponse`, `MaybeLock`, and shared `download` helpers.
- Uses `GlobalContext` and `CacheLockMode::DownloadExclusive` for synchronization and status output.

## Integration Points
- `RegistrySource::remote` uses this backend when the source is a remote registry but not sparse.
- `RegistryIndex` treats this backend as a lazy source of newline-delimited raw index files and relies on blob-hash `index_version` invalidation.
- Global “updated sources” tracking in `GlobalContext` prevents redundant registry fetches within one session.

## Risks
- The cached `git2::Tree<'static>` relies on a manual lifetime transmute plus drop ordering; incorrect changes here can become unsound.
- Backward compatibility with old HEAD-SHA cache versions must be preserved or users will see unnecessary cache rebuilds.
- Update state is split between `needs_update` and the global updated-source set; desynchronization could suppress needed fetches or cause extra network work.
- Repository initialization deliberately stays non-bare for compatibility with older Cargo layouts.

## Test/Build Signals
- Distinct paths for missing files, stale cache, old-cache compatibility, and retry-after-update imply targeted registry integration tests.
- The explicit `Drop` implementation is a structural signal that lifetime safety is a maintenance hotspot.
- Since sparse HTTP is preferred now, breakage here may surface later, so regression coverage matters even if feature velocity is low.
