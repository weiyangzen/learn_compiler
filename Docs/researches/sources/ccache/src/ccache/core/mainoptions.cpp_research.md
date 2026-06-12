# Research: sources/ccache/src/ccache/core/mainoptions.cpp
## Purpose
Implements the non-compilation `ccache` command-line surface: cache cleanup, cache inspection, statistics printing, compression reporting, result extraction, trimming, eviction, and configuration editing.

## Important APIs/Data Structures
- `core::process_main_options(int argc, const char* const* argv)` is the entrypoint for option-only invocations.
- Helper routines include `inspect_path`, `trim_dir`, `parse_compression_level`, `read_from_path_or_stdin`, `print_compression_statistics`, and the `VERSION_TEXT`/`USAGE_TEXT` templates.
- Uses `StatisticsFormat`, `ResultExtractor`, `ResultInspector`, `Manifest`, `Hash`, `ProgressBar`, `storage::local::LocalStorage`, `storage::Storage`, and `StatsLog`.

## Control Flow
- Runs `getopt_long` twice: a first pass captures environment-affecting flags like `--dir`, `--config-path`, `--format`, `--threads`, and trim settings; a second pass executes commands in user order.
- Inspection/extraction paths read a cache entry, branch on `CacheEntryType`, and delegate to manifest or result visitors before verifying the entry checksum.
- Maintenance commands call `LocalStorage` operations with progress callbacks; late eviction runs after option parsing if `--evict-*` flags were collected.

## Dependencies
- Depends on cache-entry readers, manifest/result serializers, local and remote storage abstractions, config parsing, thread pool support, hashing utilities, and generic filesystem/formatting helpers.
- Platform-sensitive behavior includes `isatty`, `open`, and `getopt_long`; AVX2 support is surfaced in version text via `util::cpu_supports_avx2()`.

## Integration Points
- This file is the bridge between CLI UX and storage internals: it edits config files, invokes local-cache maintenance, stops remote storage helpers, and formats both cache statistics and stats-log views.
- It also exposes debugging workflows (`--inspect`, `--extract-result`, `--hash-file`, `--checksum-file`) that exercise result/manifest parsing without performing compilation.

## Risks
- Two-pass option parsing means stateful options must stay correctly mirrored between passes; adding a new option in only one pass will misconfigure later commands.
- `trim_dir` intentionally rejects directories that look like the local cache (`ccache.conf` or `stats` present), so callers must not point it at the cache root.
- Some commands preserve or restore file timestamps to avoid perturbing cache LRU behavior; missing that in future changes would change cache semantics.

## Test/Build Signals
- Heavy use of `ASSERT`, exceptions, and explicit error printing suggests CLI behavior is expected to be deterministic under failure.
- The file is compiled only when `getopt_long` support exists and has multiple POSIX-only branches guarded by `HAVE_UNISTD_H`.
- Embedded compatibility aliases (`--dump-manifest`, `--dump-result`, legacy thread flags) indicate long-lived CLI contract pressure.
