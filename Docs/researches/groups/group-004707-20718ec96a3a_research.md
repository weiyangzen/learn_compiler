## `sources/elfutils/debuginfod/debuginfod.cxx`
- **Purpose:** Monolithic debuginfod server implementation: scans files and archives for build IDs, debuginfo, executables, and DWARF source references; stores an index in SQLite; serves `/buildid`, `/metadata`, `/metrics`, and `/` over libmicrohttpd; can federate misses to upstream debuginfod servers.
- **Important symbols/configuration:** `BUILDIDS` is the schema version gate (`buildids10`). `DEBUGINFOD_SQLITE_DDL` defines the full schema, including normalized path/buildid tables, file/archive scan tracking, seekable archive metadata, query views, and old-schema garbage collection. CLI parsing is centralized in `options[]`/`parse_opt()`, covering scan modes (`-F/-R/-U/-Z`), traversal, grooming, concurrency, DB pragmas, HTTP config, cache sizing, passive mode, metadata timeout, and homepage overrides.
- **Core subsystems:** `sqlite_ps` wraps prepared statements with timing and optional progress-handler timeouts; `reportable_exception` and derived types normalize user/log/HTTP error reporting; `workq`, `unique_set`, and `periodic_barrier` coordinate scanning and duplicate-request suppression; `libarchive_fdcache` caches extracted archive members in temp files with an eviction score based on age, size, reuse, and extraction latency.
- **Dependencies visible here:** elfutils (`gelf`, `libdwelf`, DWARF APIs), `libmicrohttpd`, `sqlite3`, `libarchive`, `json-c`, POSIX/fts/pthreads/signals, optional `liblzma` for seekable xz extraction, optional RPM headers for IMA signature extraction, and the local debuginfod client API for federation.
- **Integration role:** `handle_buildid()` queries SQLite views (`_query_d2`, `_query_e2`, `_query_s`) and dispatches to file or archive serving paths. Archive serving can use cached extractions, seekable xz offsets recorded in `_r_seekable`, or full sequential libarchive extraction. Scanning paths feed the same schema via `scan_source_file()` and `scan_archive_file()`. Grooming prunes stale rows and refreshes SQLite statistics.
- **Risks:** Heavy reliance on global mutable state across threads; only one RW and one RO SQLite connection for most operations; signal handlers mutate globals and interrupt DB connections; `--scan-archive EXT=CMD` shells out and depends on `shell_escape()` rather than argument-vector exec; metadata queries are bounded by `metadata_maxtime_s` but can still be expensive; path canonicalization is split between DWARF-style canonicalization and `realpath()` resolution; temp-file cache behavior depends on filesystem free-space heuristics.
- **Study notes:** The schema/view design is central to understanding request handling. Trace these paths first: `parse_opt()` -> `main()` startup, `handler_cb()` -> `handle_buildid()`/`handle_metadata()`, `scan()` -> `scan_source_file()`/`scan_archive_file()`, then `groom()`. The xz seekability path and IMA extraction are compile-time feature branches worth isolating separately.

## `sources/elfutils/debuginfod/debuginfod.h.in`
- **Purpose:** Public C API declaration template for the libdebuginfod client library.
- **Important symbols/configuration:** Defines environment variable names controlling client behavior, including `DEBUGINFOD_URLS`, cache path, timeout, progress, verbosity, retry limit, max size/time, extra headers file, and IMA cert path. `DEBUGINFOD_SONAME` is substituted at configure time.
- **API surface:** Session lifecycle (`debuginfod_begin`, `debuginfod_end`), artifact fetchers (`debuginfod_find_debuginfo`, `..._executable`, `..._source`, `..._section`, `..._metadata`), progress callback wiring, verbose FD control, user-data storage, current URL/header inspection, and outgoing HTTP header injection.
- **Integration role:** The server implementation in `debuginfod.cxx` consumes this API when federating local misses to upstream debuginfod servers and when propagating incoming headers.
- **Risks/study notes:** Functions return negative POSIX-style error codes and optionally allocate `*path`, so caller ownership is part of the ABI contract. This file is declarations only; behavior, retry policy, and cache semantics are intentionally not visible here.

## `sources/elfutils/debuginfod/libdebuginfod.map`
- **Purpose:** ELF version script controlling exported `libdebuginfod` symbols and symbol-version evolution.
- **Important symbols/configuration:** Symbols are introduced incrementally from `ELFUTILS_0.178` through `ELFUTILS_0.195`. Newer APIs are added without removing earlier versions: section lookup, metadata lookup, header access, verbose FD control, and default progress callback all appear as later ABI extensions.
- **Integration role:** This is the shared-library ABI contract corresponding to declarations in `debuginfod.h.in`.
- **Risks/study notes:** Any change to public API must be reflected here to preserve versioned ABI. It is also the quickest source for determining when a client-facing symbol became available.

## `sources/elfutils/lib/Makefile.am`
- **Purpose:** Automake fragment for the internal `libeu.a` convenience library.
- **Important symbols/configuration:** Pulls common rules from `config/eu.am`, adds PIC flags, includes `../libelf` headers, builds `libeu.a` from utility sources (`xmalloc`, `xasprintf`, `crc32*`, `color`, `error`, `printversion`, search helpers), and installs no public library target here.
- **Dependencies/integration:** `noinst_HEADERS` exposes internal support headers, including `system.h`, `libeu.h`, `color.h`, `bpf.h`, and hash-table helpers. `libeu.manifest` records object membership for dependency tracking.
- **Risks/study notes:** `dynamicsizehash.c` and `dynamicsizehash_concurrent.c` are `EXTRA_DIST`, not directly compiled as standalone units, which matches their macro-template usage pattern.

## `sources/elfutils/lib/bpf.h`
- **Purpose:** Minimal local replacement for selected `linux/bpf.h` definitions.
- **Important symbols/configuration:** Defines classic/eBPF opcode class macros, ALU/JMP sub-opcodes, width/addressing constants, `BPF_PSEUDO_MAP_FD`, `MAX_BPF_REG`, and a compact `struct bpf_insn`.
- **Dependencies/integration:** Depends only on `<stdint.h>`. Intended to decouple elfutils code from kernel header availability or version drift.
- **Risks/study notes:** It is explicitly minimal, so code including it must not assume full kernel UAPI coverage. Bitfield layout in `struct bpf_insn` is ABI-sensitive and compiler-dependent in principle, though this mirrors common kernel-style declarations.

## `sources/elfutils/lib/color.c`
- **Purpose:** Implements shared `--color[=WHEN]` argument parsing and color-style initialization for elfutils tools.
- **Important symbols/configuration:** Exposes `color_argp`; tracks global `color_mode`; fills global escape-sequence strings like `color_address`, `color_mnemonic`, and operand/style variants. `ELFUTILS_COLORS` is parsed as colon-separated `name=value` pairs and translated to ANSI escape sequences via `xasprintf`.
- **Dependencies/integration:** Uses `argp`, `system.h`, `libeu.h`, and `color.h`. This is library-style shared CLI support rather than a standalone program.
- **Behavioral notes:** `--color=auto` resolves immediately using `isatty(STDOUT_FILENO)`. Invalid values print a formatted error plus `argp_help()` and then `exit(EXIT_FAILURE)`.
- **Risks/study notes:** Global mutable strings are process-wide and effectively one-shot initialized; allocated color strings are not freed here. Parsing is strict and hard-fails, so callers inherit that CLI behavior automatically.

## `sources/elfutils/lib/color.h`
- **Purpose:** Public/internal header for the color-output subsystem implemented in `color.c`.
- **Important symbols/configuration:** Declares `color_argp`, packed `enum color_enum`, the global color-mode variable, and all color escape-string globals plus `color_off`.
- **Integration role:** Tools can import a common argp child parser and shared color state rather than each reimplementing CLI parsing.
- **Risks/study notes:** The API is global-state oriented, not reentrant or instance-scoped. The packed enum affects layout/ABI if embedded elsewhere.

## `sources/elfutils/lib/crc32.c`
- **Purpose:** Table-driven CRC-32 implementation.
- **Important symbols/configuration:** `crc32_table[256]` is precomputed; `crc32(uint32_t crc, unsigned char *buf, size_t len)` complements the input CRC, folds bytes through the table, and returns the complemented result.
- **Dependencies/integration:** Very small utility used by file-level checksum code such as `crc32_file.c`.
- **Risks/study notes:** The buffer parameter is non-`const` even though the function only reads from it. Algorithm choice and polynomial are implicit in the precomputed table, not documented in comments beyond source provenance.

## `sources/elfutils/lib/crc32_file.c`
- **Purpose:** Computes a file descriptor’s CRC-32, preferring `mmap` and falling back to `pread`.
- **Important symbols/configuration:** `crc32_file(int fd, uint32_t *resp)` first `fstat`s, then tries full-file mapping; on `ENOMEM` it halves the mapping size down to page multiples; otherwise it iterates with `pread` into an 8 KiB stack buffer.
- **Dependencies/integration:** Uses `crc32()` from `crc32.c`, plus `libeu.h`, `system.h`, `mmap`, `pread`, and `TEMP_FAILURE_RETRY`.
- **Risks/study notes:** `size_t mapsize = st.st_size` narrows `off_t` to `size_t`; the remap loop uses `MAP_FIXED` to slide the mapping window; callers must inspect the `-1` return path for I/O failure.

## `sources/elfutils/lib/dynamicsizehash.c`
- **Purpose:** Macro-instantiated open-addressing hash-table implementation with optional iteration, reverse iteration, and overwrite support.
- **Important symbols/configuration:** Requires preprocessor definitions like `NAME`, `TYPE`, and `COMPARE`; optional `ITERATE`, `REVERSE`, `OVERWRITE`, and `HASHTYPE` alter emitted behavior. Core helpers are `lookup()`, `insert_entry_2()`, `NAME##_init/free/insert/find`, and optionally `NAME##_overwrite` and `NAME##_iterate`.
- **Implementation details:** Uses double hashing, forbids zero hash values by rewriting them to `1`, and resizes when load exceeds 90%. Rehashing preserves iteration order when enabled.
- **Dependencies/integration:** Paired with `dynamicsizehash.h`; depends on `next_prime()` and `system.h`. It is a template source, not a normal compilation unit.
- **Risks/study notes:** Failure to grow the table leaves the old table in place and may eventually make insertion behavior pathological. `find` returns `NULL` on miss, so `TYPE` is expected to be pointer-like or tolerate zero. Macro users need to keep header/source feature macros aligned.

## `sources/elfutils/lib/dynamicsizehash.h`
- **Purpose:** Macro-template header that emits hash-table entry/type declarations and function prototypes matching `dynamicsizehash.c`.
- **Important symbols/configuration:** Requires `NAME` and `TYPE`; optional `ITERATE` and `HASHTYPE`; generates `name##_ent`, the table struct, and prototypes for `init`, `free`, `insert`, `overwrite`, `find`, and optionally `iterate`.
- **Dependencies/integration:** Declares external `next_prime(size_t)` and is designed for repeated inclusion with different macro bindings.
- **Risks/study notes:** The header always declares `name##_overwrite`, but the source only defines it when `OVERWRITE` is enabled, so mismatched macro setups can create link-time surprises. The cleanup `#undef`s are skipped if `NO_UNDEF` is set, which matters for multi-include template patterns.
