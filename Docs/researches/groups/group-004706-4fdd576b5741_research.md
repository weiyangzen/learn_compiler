## `sources/elfutils/debuginfod/debuginfod-client.c`

Purpose: implements the `libdebuginfod` client side for fetching `debuginfo`, `executable`, `source`, `section`, and `metadata` objects, with local cache management, parallel libcurl queries, optional IMA signature verification, and a stubbed-out bootstrap mode under `DUMMY_LIBDEBUGINFOD`.

Important symbols/configuration:
- `struct debuginfod_client`: persistent client state for progress callback, user data, last winning URL, outgoing headers, verbose fd, shared `CURLM *server_mhandle`, saved response headers, and optional IMA key list.
- `debuginfod_begin` / `debuginfod_end`: lifecycle; `pthread_once` lazily initializes libcurl via `libcurl_init`.
- `debuginfod_query_server_by_buildid`: main retrieval path for build-id keyed objects; handles cache lookup, cleanup, URL parsing, parallel download, retries, temp-file rename, optional section extraction fallback.
- `debuginfod_find_metadata`: separate metadata query path; aggregates JSON from multiple servers and caches the merged result.
- Cache/config constants: `cache_clean_interval_filename`, `cache_miss_filename`, `cache_max_unused_age_filename`, `metadata_retention_filename`, `default_timeout`, `default_retry_limit`.
- Environment-driven behavior is central: `DEBUGINFOD_URLS`, `DEBUGINFOD_CACHE_PATH`, `DEBUGINFOD_TIMEOUT`, `DEBUGINFOD_MAXTIME`, `DEBUGINFOD_MAXSIZE`, `DEBUGINFOD_HEADERS_FILE`, progress/verbose env vars, and `DEBUGINFOD_IMA_CERT_PATH` when IMA is enabled.
- Compile-time branches:
  - `DUMMY_LIBDEBUGINFOD`: all public APIs degrade to `-ENOSYS`/no-op.
  - `ENABLE_IMA_VERIFICATION`: enables OpenSSL/imaevm-backed signature/key loading and verification.

Dependencies:
- Network/HTTP: `libcurl` multi interface, header callbacks, redirect handling, protocol restrictions.
- ELF/section extraction: `libelf`/`gelf` (`elf_begin`, `elf_nextscn`, `gelf_getshdr`, `elf_rawdata`).
- Filesystem walking/cleanup: `fts`, `regex`, `utime/futimens`, temp files via `mkstemp`.
- Metadata merging: `json-c`.
- Optional crypto verification: OpenSSL + `imaevm.h`.

Integration role:
- This is the library backend used by CLI/frontend consumers such as `debuginfod-find`.
- It exposes stable public entry points (`debuginfod_find_*`, header/progress/user-data setters/getters) while internally reusing one `CURLM` handle for connection cache reuse across queries.
- Section queries integrate with whole-file fetching: if direct `/section/` lookup is unsupported or disallowed, the code downloads `debuginfo`/`executable` and slices the requested ELF section locally.
- Metadata queries intentionally aggregate across all reachable servers instead of choosing one winner.

Risks:
- Cache naming for sources/sections uses `path_escape`; comments explicitly admit possible truncation/collision tradeoffs for very long names.
- Several TOCTOU/race windows are tolerated rather than eliminated: cache cleanup vs. download creation, negative-hit empty files, concurrent rename/unlink patterns.
- `perform_queries` busy-waits with `curl_multi_wait(..., 1000, ...)`; behavior is robust but coarse-grained.
- Metadata aggregation treats many server failures as partial success, so callers may get incomplete results with `"complete": false`.
- IMA enforcement can reject valid content if headers, key material, or signature metadata are absent/malformed; section queries are explicitly skipped in enforcing mode and must fall back to full-file download.
- Error mapping compresses many curl/HTTP failure modes into generic `-ENOENT`/POSIX-like codes, which can hide root cause detail unless verbose logging is enabled.

Study notes:
- Best entry path for reading is `debuginfod_query_server_by_buildid` plus helpers in order: `make_cache_path` -> `debuginfod_clean_cache` -> `init_server_urls` -> `init_handle` -> `perform_queries`.
- For cache semantics, note three distinct cases: cache hit with data, cached negative hit via empty file, and expired metadata cache.
- For ABI/public surface, the meaningful exported API here is the `debuginfod_*` family at file end; most other functions are internal plumbing.
- For security review, focus on protocol restriction, filename escaping, header parsing, and the IMA verification path (`load_ima_public_keys`, `debuginfod_validate_imasig`, `debuginfod_verify_hash`).

## `sources/elfutils/debuginfod/debuginfod-find.c`

Purpose: command-line frontend for the library above. It parses subcommands, optionally extracts a GNU build-id from an ELF path, dispatches to `debuginfod_find_*`, prints either the cached file path or pretty JSON metadata, and supports cancellation/progress reporting.

Important symbols/configuration:
- `main`: orchestrates client creation, signal setup, `argp` parsing, build-id-or-path resolution, command dispatch, and result printing.
- `progressfn`: CLI-specific progress callback; aborts on SIGINT and either delegates to `debuginfod_default_progressfn` or emits throttled `"Progress a / b"` lines.
- `handle_sigint`: flips `interrupted` so in-flight library calls can stop cleanly through the progress callback.
- `parse_opt` / `argp`: only supported option is `-v`; on `verbose > 1` it enables library verbose fd logging.
- Supported verbs are encoded directly in dispatch logic and mirrored in `args_doc`: `debuginfo`, `executable`, `source`, `section`, `metadata`.

Dependencies:
- Public client API from `debuginfod.h`.
- ELF build-id extraction via `libdwelf`/`gelf` (`dwelf_elf_begin`, `dwelf_elf_gnu_build_id`).
- CLI parsing via `argp`.
- Optional metadata pretty-printing via `json-c` unless built in `DUMMY_LIBDEBUGINFOD` mode.

Integration role:
- Thin executable wrapper over the library; it does not implement fetching itself.
- It validates command shapes the library expects, especially absolute paths for `source` and required section/key/value arguments.
- It exercises library extras beyond raw fetch: user data setter, header/url inspection under verbosity, and JSON-file-to-stdout rendering for metadata responses.

Risks:
- Build-id parsing only treats lowercase hex as hex input; uppercase hex strings are treated as file paths.
- The program ends the `debuginfod_client` before printing `cache_name`, which is fine because the path is separately allocated, but header/url reporting must happen before `debuginfod_end`.
- Metadata output trusts the cached file to contain valid JSON; if the cache is corrupted, the CLI errors after a nominally successful fetch.
- `-v` semantics are slightly layered: one `-v` affects CLI progress/header reporting, `-vv` additionally enables library verbose tracing to stderr.

Study notes:
- The control flow is simple: parse args -> maybe derive build-id from ELF -> call one library function -> optionally pretty-print metadata -> print cached path.
- The main behavioral differences between verbs live in argument validation and output mode, not transport logic.
- For understanding cancellation, read `handle_sigint` + `progressfn` together with the library’s `progressfn_cancel` checks.
- For tests or scripted use, note that success returns the cache path on stdout for file queries, but pretty JSON for metadata queries.
