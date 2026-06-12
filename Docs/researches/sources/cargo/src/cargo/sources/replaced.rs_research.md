# Research: sources/cargo/src/cargo/sources/replaced.rs

## Purpose
This file implements source replacement as a thin adapter around another `Source`. It lets Cargo treat one source ID as replaced by another while preserving outward-facing package/source identities for resolver and user messaging.

## Important APIs/Data Structures
- `ReplacedSource<'gctx>` stores `to_replace`, `replace_with`, and `inner: Box<dyn Source>`.
- It implements the full `Source` trait by remapping `Dependency`, `PackageId`, `Package`, and `Summary` source IDs between the original and replacement sources.
- `is_builtin_replacement` special-cases crates.io-to-crates.io replacement used for sparse/builtin behavior.

## Control Flow
- `query` clones the dependency, rewrites its source from `to_replace` to `replace_with`, delegates to `inner.query`, and maps every returned summary back to the original source ID before invoking the caller callback.
- `download` and `finish_download` similarly rewrite the requested package to the replacement source, delegate, and map returned packages back to the original source.
- `describe` and error contexts suppress explicit replacement wording for builtin crates.io replacement, but include contextual “failed to query/download replaced source” messages for user-configured replacements.
- `add_to_yanked_whitelist` rewrites package IDs to the replacement source before forwarding.

## Dependencies
- Depends on the general `Source` abstraction, `IndexSummary`, `MaybePackage`, and Cargo core types like `Dependency`, `Package`, `PackageId`, and `SourceId`.
- Uses source-mapping helpers on `Dependency`, `Summary`, and `Package`.

## Integration Points
- This sits between the resolver/package downloader and the actual replacement source implementation.
- It preserves user-visible identity for replaced packages while still using the replacement backend’s checksum/query/download behavior.
- Builtin crates.io replacement avoids noisy replacement messaging for sparse-registry migration paths.

## Risks
- Any missed source-ID rewrite would leak replacement identities into lockfiles, diagnostics, or package metadata.
- Error-context suppression for builtin replacements is intentional; changing it alters user-visible behavior.
- `is_yanked` currently forwards directly without rewriting the package ID, so correctness depends on callers providing an ID already suitable for the inner source or on downstream handling.

## Test/Build Signals
- This file is small but resolver-visible; source replacement integration tests are the main correctness signal.
- Query/download roundtrips should verify that returned packages and summaries still appear to originate from the original source.
- User-facing `describe` and error-context behavior are likely snapshot-test sensitive.
