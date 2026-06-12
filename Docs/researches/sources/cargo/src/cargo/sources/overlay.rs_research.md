# Research: sources/cargo/src/cargo/sources/overlay.rs

## Purpose
`overlay.rs` implements a private `Source` wrapper that overlays one source on top of another, making packages from a local source appear as if they belong to the remote source. The code explicitly frames this as a dangerous internal-only mechanism intended for narrow workflows such as pre-publication verification.

## Important APIs/data structures
- `DependencyConfusionThreatOverlaySource<'gctx>` owns:
  - `local: Box<dyn Source>`
  - `remote: Box<dyn Source>`
- `new(local, remote)` logs the overlay relationship and constructs the wrapper.
- The `Source` implementation forwards most capabilities while reconciling source IDs between local and remote identities.

## Control flow
The wrapper preserves the remote `SourceId` as its public identity. On `query`, it first maps the requested dependency from remote source ID to local source ID, queries the local source, remaps returned summaries back to the remote source ID, stores those summaries in a collision set, and then queries the remote source while suppressing duplicates and logging collisions.

On `download`, it first attempts to download the mapped local package ID. If successful, it remaps any ready package back to the remote source ID; otherwise it falls back to the remote source. `finish_download` always delegates to the remote source because the local overlay is not expected to initiate download-based fetches. Capabilities such as checksum support and `requires_precise` are composed conservatively across both sources.

## Dependencies
- The dynamic `Source` trait and `MaybePackage`.
- `IndexSummary` mapping helpers.
- Core dependency and package ID source remapping methods.
- `tracing` for collision/debug logging.

## Integration points
- `SourceConfigMap::load_overlaid` wraps sources with this type when explicit overlay mappings are configured.
- It serves as an internal mitigation/verification aid rather than a public Cargo feature.

## Risks
- The file itself calls the idea a "massive footgun"; wrong usage can mask the true origin of packages and create dependency-confusion-style ambiguity.
- Query and download semantics depend on correct source-ID remapping; any mismatch would produce packages whose identity does not match their contents.
- Remote yanked-status checks are authoritative even for locally overlaid packages, which may or may not match all intended workflows.

## Test/build signals
There are no local tests. The implementation is short and mechanically straightforward, but its safety depends on being used only in controlled internal contexts.
