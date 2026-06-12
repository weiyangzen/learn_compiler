# Research: sources/ccache/misc/upload-redis

## Purpose
This Python utility uploads a local on-disk ccache directory into a Redis remote storage namespace.

## Important APIs/Data Structures
- Environment inputs: `REDIS_CONF`, `REDIS_USERNAME`, `REDIS_PASSWORD`, `CCACHE_DIR`.
- Redis client objects: `context`, `pipe`.
- Local scan state: `filelist` tuples `(mtime, dirpath, filename, filesize)`, counters, and a size-based batching threshold.

## Control Flow
The script connects to Redis, walks the local ccache tree excluding `tmp` and `.lock` files, sorts files by modification time, filters to cache object files ending in `R` or `M`, reconstructs Redis keys from the directory fanout, reads file bytes, enqueues `SETNX` or `SET` commands in batches of roughly 64 MiB, executes pending pipelines, and prints summary counts.

## Dependencies
It depends on Python packages `redis`, `progress`, and `humanize`, plus access to a Redis-compatible endpoint.

## Integration Points
- Counterpart to `misc/download-redis`.
- Bridges ccache’s local storage layout with its remote Redis storage backend naming convention.

## Risks
The script reads full object files into memory and uses `os.get_terminal_size()` without a fallback. It also defaults to `SETNX`, so stale remote entries will be preserved rather than refreshed unless the script is modified.

## Test/Build Signals
A completed upload progress bar and the final object-count summary are the direct runtime signals.
