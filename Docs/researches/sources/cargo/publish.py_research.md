# Research: sources/cargo/publish.py

## Purpose
Automates publishing selected Cargo workspace crates to crates.io as part of Cargo's release process. It is intended for release-team automation rather than day-to-day development.

## Important APIs/Data Structures
The main data structure is the ordered `TO_PUBLISH` list of crate paths. Key functions are `already_published`, `maybe_publish`, and `main`.

## Control Flow
`main` iterates `TO_PUBLISH` and calls `maybe_publish` for each path. `maybe_publish` reads the crate's `Cargo.toml`, extracts `name` and `version` via regex, calls `already_published` to probe the static crates.io download URL, and if the version is absent runs `cargo publish --no-verify` in that crate directory. `already_published` treats HTTP 4xx responses as "not published" and re-raises other HTTP failures.

## Dependencies
Uses Python standard library modules `os`, `re`, `subprocess`, `urllib.request`, and `urllib.error.HTTPError`.

## Integration Points
This script encodes Cargo's release ordering and publishes not only the top-level crate but also credential helpers and supporting libraries. Comments explicitly tie the list to CI token allowlisting and the release-team automation repository.

## Risks
The manifest parsing is regex-based rather than TOML-based, which is simple but fragile. Using `cargo publish --no-verify` skips local verification steps, so correctness depends on prior CI/build gates. Network and crates.io availability are also external failure points.

## Test/Build Signals
The script prints clear status lines like `Starting publish...`, per-crate skip messages, and `Publish complete!`. Its main operational signal is whether `cargo publish` commands succeed for unpublished versions.
