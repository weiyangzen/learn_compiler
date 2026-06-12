# Research: sources/cargo/src/cargo/util/canonical_url.rs

## Purpose
This file defines `CanonicalUrl`, Cargo’s internal-only normalized URL wrapper used for identity comparisons and hashing. It exists to collapse equivalent repository/registry URLs that differ in superficial formatting.

## Important APIs/Data Structures
- `CanonicalUrl(Url)` is a newtype around `url::Url`.
- `CanonicalUrl::new` performs canonicalization.
- `raw_canonicalized_url` exposes the normalized `Url` only for internal data-structure use.
- `impl Hash` hashes `Url::as_str()` explicitly for stable internal identity behavior.

## Control Flow
- `new` clones the input URL, rejects cannot-be-a-base URLs, strips a trailing slash, lowercases GitHub host/path content by forcing `https`, and strips a trailing `.git` path suffix.
- The resulting normalized URL is stored without exposing a general string conversion API, discouraging use for user-visible output or fetch behavior.

## Dependencies
- Depends only on Cargo’s `CargoResult`, standard hashing traits, and `url::Url`.

## Integration Points
- `SourceId::canonical_url()` and registry authentication code use this type as the cache/config identity key.
- Alternate-registry name discovery in `util/auth/mod.rs` depends on canonical URL equality to match environment/config index URLs.
- Hashing behavior matters for maps keyed by canonical source identity.

## Risks
- Canonicalization is intentionally partial and policy-laden; changing it can alter cache keys, credential lookup, and source identity matching.
- GitHub-specific lowercase normalization is pragmatic rather than globally correct for all hosts.
- Rejecting cannot-be-a-base URLs limits supported URL shapes and can surface as configuration errors.

## Test/Build Signals
- This file is small but identity-critical; regression tests should cover trailing slashes, `.git`, GitHub case folding, and unsupported URL forms.
- Breakage tends to manifest indirectly as duplicated sources, missed credentials, or cache misses.
