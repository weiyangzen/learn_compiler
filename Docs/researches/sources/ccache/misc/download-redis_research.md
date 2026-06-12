# Research: sources/ccache/misc/download-redis

## Purpose
This Python utility reconstructs a local ccache directory from objects stored in a Redis remote backend.

## Important APIs/Data Structures
- Environment inputs: `REDIS_CONF`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `CCACHE_DIR`.
- Redis client objects: `context`, `pipe`.
- Object classification uses the `ccache:` key prefix and magic bytes `0xcc 0xac`, with type byte `0` for result objects and `1` for manifests.

## Control Flow
The script parses Redis connection settings, opens a client and pipeline, tries to read key count for progress reporting, iterates through `scan_iter()`, filters keys to the `ccache:` namespace, fetches each object, classifies it by header bytes, maps keys into the two-level on-disk ccache layout, writes missing files, advances a progress bar or spinner, and prints aggregate counts and size.

## Dependencies
It depends on third-party Python packages `redis`, `progress`, and `humanize`, plus a reachable Redis-compatible endpoint.

## Integration Points
- Bridges between ccache’s Redis storage backend and the local on-disk cache structure.
- Useful for debugging or migration of remote cache contents.

## Risks
The script assumes current ccache object magic and filename layout. It also uses `os.get_terminal_size()` without fallback, which can fail in non-interactive environments.

## Test/Build Signals
A completed progress display and the final object-count summary are the main runtime signals. Restored files under `CCACHE_DIR` are the tangible output.
