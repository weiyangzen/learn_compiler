# Research: sources/cargo/src/cargo/util/into_url.rs

## Purpose
This module defines a lightweight conversion trait for turning common Cargo input types into `url::Url`.

## Important APIs/Data Structures
- `trait IntoUrl { fn into_url(self) -> CargoResult<Url>; }`
- Implementations exist for `&str`, `&Path`, and `&PathBuf`.

## Control Flow
- String conversion uses `Url::parse`.
- If a string starts with `git@` and parsing fails, the error message includes an SSH URL suggestion using `ssh://` plus a `:` to `/` rewrite.
- Path conversions use `Url::from_file_path` and return a formatted path-specific error if conversion fails.

## Dependencies
- Uses `url::Url`, `CargoResult`, and standard path types.

## Integration Points
- Re-exported from `util/mod.rs`.
- Used by `into_url_with_base.rs` and likely by source/network configuration paths that accept both URLs and filesystem locations.

## Risks
- There is no owned `String` implementation, so callers often need a borrowed form.
- `Url::from_file_path` has platform-specific rules and may reject paths the user considers valid.
- Error text is policy-heavy and part of the UX for malformed Git URLs.

## Test/Build Signals
This file has no local tests. Its main validation comes from integration with URL-consuming callers and the explicit Git SSH hint path.
