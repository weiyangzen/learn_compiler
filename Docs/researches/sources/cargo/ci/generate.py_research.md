# Research: sources/cargo/ci/generate.py

## Purpose
This script generates static HTML redirect pages for moved Cargo documentation routes. It lets published sites keep old URLs working by redirecting to canonical `doc.rust-lang.org` locations.

## Important APIs/Data Structures
- `MAPPING` maps legacy HTML filenames to either explicit destination URLs or `None`, which means "redirect to the Cargo reference path with the same filename".
- `TEMPLATE` is the HTML payload containing both a meta refresh and a JavaScript `window.location.replace`.
- `main()` iterates over sorted mapping keys and writes one file per page.

## Control Flow
- For each mapped filename, the script resolves the final target URL.
- If the mapping value is `None`, it constructs a default `https://doc.rust-lang.org/cargo/reference/<name>` URL.
- It writes a small HTML redirect file into the current directory.

## Dependencies
- Pure Python standard library script; no imports are needed.
- Assumes it is run from the directory where the redirect files should be created.

## Integration Points
- Used by the contributor-docs deploy workflow after mdBook output is assembled.
- Supports Cargo documentation hosting by preserving backward-compatible entry points.

## Risks
- Redirect mapping is hand-maintained, so moved pages can become stale if docs structure changes.
- It overwrites files unconditionally, which is fine for generated output but dangerous if run in the wrong directory.

## Test/Build Signals
- Successful execution yields one redirect file per mapping entry.
- The real signal is whether old published URLs redirect correctly in the deployed docs site.
