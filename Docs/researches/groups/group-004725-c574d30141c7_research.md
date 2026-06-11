## `sources/elfutils/tests/run-allregs.sh`
Purpose: golden-output regression test for `${abs_builddir}/allregs -e`, validating register inventories extracted from many ELF/core fixtures across x86, x86_64, PowerPC 32/64, s390 32/64, SPARC 32/64, Alpha, ARM, AArch64, x32, m68k, and RISC-V. Key symbol is `regs_test()`, which writes stdin into `good.regs`, calls `testfiles`, then `testrun_compare` for each fixture; dependencies are `test-subr.sh`, `allregs`, and the listed `testfile*` artifacts. Integration role is ABI-facing: it locks down register names, numbering, classes, and bit widths exactly as elfutils reports them. Risks: extremely brittle to legitimate backend naming/order changes, hardcoded expected dumps are large and hard to review, and fixture regeneration is external (`run-readelf-mixed-corenote.sh` comments); study note: this file is effectively the architecture register schema corpus for `allregs`.

## `sources/elfutils/tests/run-annobingroup.sh`
Purpose: verifies that annobin-created ELF section groups survive `strip`, split-debug generation, `unstrip`, and bytewise comparison. Important operations are `readelf -g`, `strip -f`, `unstrip -o`, and `elfcmp`; it exercises three fixtures covering generic, i386 PIC/COMDAT, and x86_64 hot/unlikely group cases. Integration role is preserving section-group signatures/names across debug splitting and remerge paths. Risks: depends on exact section indexes and names, skips `elflint` for one case because unknown notes are tolerated, and fixture generation is commented rather than scripted inline.

## `sources/elfutils/tests/run-ar-N.sh`
Purpose: tests `ar`’s `-N` instance selector with duplicate member names. It creates `test.ar` containing three distinct `testfile` payloads, then validates targeted extract (`-x -N`) and delete (`-d -N`) behavior via `diff` and `ar -t`. Integration role is command-line semantics for archives with repeated headers, a classic archive edge case. Risk: assumes member ordering is stable and uses plain text payloads, so it checks selection logic rather than broader archive metadata.

## `sources/elfutils/tests/run-ar.sh`
Purpose: broad `ar` regression covering normal create/list/delete flows and nested archives with duplicate and long member names. Important steps: build sorted `objects.list`, create `test.ar`, then compile tiny C objects, assemble `inner2.ar -> inner1.ar -> outer.ar`, and verify `${abs_builddir}/ar-extract-ar` output for symbol tables and raw headers. Integration role is both ordinary archive manipulation and recursive archive parsing/long-name handling. Risks: depends on host `gcc`, shell glob/sort behavior, and exact textual formatting of `ar-extract-ar`; study note: the nested-archive block is the high-value part.

## `sources/elfutils/tests/run-arextract.sh`
Purpose: validates `${abs_builddir}/arextract` against the built `libelf.a`. It loops over `${abs_top_builddir}/libelf/*.o`, extracts each named member from the archive into a temp file, and `cmp`s bytes with the original object. Integration role is archive member extraction correctness for libelf-based tooling. Risk: silently skips when only shared libraries are built, so coverage depends on build mode.

## `sources/elfutils/tests/run-arsymtest.sh`
Purpose: compares archive symbol-table enumeration from elfutils code against `${NM} -s`. Key flow: derive a normalized expected list from `nm`, run `${abs_builddir}/arsymtest` to emit another list, sort both, then `cmp`. Integration role is validating libelf archive symbol parsing against a conventional external oracle. Risks: output normalization is fragile (`sed` ranges assume a specific `nm` layout), and test returns `77` if `libelf.a` is absent.

## `sources/elfutils/tests/run-attr-integrate-skel.sh`
Purpose: tests split-DWARF skeleton/split-unit attribute integration for DWARF v4 and v5. It feeds `testfile-splitdwarf-{4,5}` into `${abs_builddir}/attr-integrate-skel` and checks specific merged values like `addr_base`, `low_pc`, and whether skeleton units use `high_pc` or `ranges`. Integration role is DWARF consumer correctness when reading `.dwo`-backed compilation units. Risk: expected offsets are fixture-specific and tightly coupled to producer/layout details.

## `sources/elfutils/tests/run-backtrace-core-aarch64.sh`
Purpose: per-architecture wrapper selecting AArch64 core-file backtrace validation. The only important symbol is `check_core aarch64` from `backtrace-subr.sh`; comments document that the fixture is a static `backtrace-child` core. Integration role is ensuring the shared helper exercises the AArch64 unwind path with prerecorded artifacts. Risk: almost all logic is hidden in the helper, so this file mostly binds fixture naming and provenance.

## `sources/elfutils/tests/run-backtrace-core-i386.sh`
Purpose: thin wrapper for i386 core backtrace tests via `check_core i386`. Dependency is entirely `backtrace-subr.sh` plus matching `backtrace.i386.*` fixtures. Integration role is architecture dispatch into shared backtrace regression logic. Risk: no local assertions; failures usually originate in helper behavior or fixture mismatch.

## `sources/elfutils/tests/run-backtrace-core-ppc.sh`
Purpose: selects PowerPC core unwinding coverage with `check_core ppc`. Comments capture how the static executable/core were produced, which is useful for fixture regeneration. Integration role is validating PPC-specific unwind interpretation through the generic helper. Risk: fixture generation assumptions include `-m32 -static`, so portability is limited.

## `sources/elfutils/tests/run-backtrace-core-s390.sh`
Purpose: wrapper around `check_core s390` for 31/32-bit s390 core backtraces. Dependency surface is minimal: `backtrace-subr.sh` plus prerecorded fixtures. Integration role is architecture-specific regression coverage for libdwfl stack walking. Risk: no inline expectations, so study should move to the helper when behavior matters.

## `sources/elfutils/tests/run-backtrace-core-s390x.sh`
Purpose: wrapper for 64-bit s390x core unwinding via `check_core s390x`. It exists to bind the right fixture family into shared backtrace assertions. Integration role is coverage of s390x register/unwind conventions. Risk: all real semantics live outside this file.

## `sources/elfutils/tests/run-backtrace-core-sparc.sh`
Purpose: wrapper for SPARC core unwinding with `check_core sparc`. Dependency is `backtrace-subr.sh`; copyright origin differs, but structure matches the other wrappers. Integration role is keeping SPARC fixtures in the common backtrace matrix. Risk: test value is only as good as helper coverage and fixture freshness.

## `sources/elfutils/tests/run-backtrace-core-x32.sh`
Purpose: wrapper for x32 ABI core backtraces via `check_core x32`. Comments document fixture production with `gcc -mx32 -static`, which matters because x32 is ABI-distinct from x86_64. Integration role is protecting mixed 64-bit register width / 32-bit pointer ABI unwind behavior. Risk: x32 environments are rare, so fixture drift may be hard to notice elsewhere.

## `sources/elfutils/tests/run-backtrace-core-x86_64.sh`
Purpose: wrapper invoking `check_core x86_64` for standard 64-bit x86 core unwinding. It depends on `backtrace-subr.sh` and corresponding prerecorded artifacts. Integration role is baseline architecture coverage for backtrace-from-core. Risk: no file-local diagnostics beyond helper failures.

## `sources/elfutils/tests/run-backtrace-data.sh`
Purpose: tests `${abs_builddir}/backtrace-data`, which introspects its own registers/maps and emits backtrace data. Important configuration: unsets `VALGRIND_CMD`, captures stdout/stderr separately, tolerates exit `77`, and then runs `check_unsupported` plus `check_all`. Integration role is validating live-process data collection rather than core-file replay. Risks: environment-sensitive by design and explicitly incompatible with valgrind.

## `sources/elfutils/tests/run-backtrace-demangle.sh`
Purpose: verifies `stack` output from a C++ core includes demangled symbols and frame limiting behavior. Key checks: respects `ELFUTILS_DISABLE_DEMANGLE`, disables valgrind during dump, expects exit code `1` with “shown max number of frames”, and greps for `f` and `cxxfunc(int)`. Integration role is user-facing symbol presentation from unwind stacks. Risks: depends on partial unwind depth and exact stderr wording, so toolchain/glibc changes can make it flaky.

## `sources/elfutils/tests/run-backtrace-dwarf.sh`
Purpose: tests `${abs_builddir}/backtrace-dwarf`, which ptraces/introspects itself and validates DWARF-based unwinding. It disables valgrind, captures outputs, then uses `check_native_unsupported` and `check_main`. Integration role is live DWARF unwind-path coverage separate from core-based tests. Risks: very host-sensitive, especially because ptrace and unwind info availability vary.

## `sources/elfutils/tests/run-backtrace-fp-core-aarch64.sh`
Purpose: AArch64 frame-pointer fallback core test, selecting `check_core aarch64.fp`. Comments matter: fixture was built without async unwind tables but with frame pointers, so it stresses non-CFI unwinding. Integration role is ensuring libdwfl can walk FP chains when `.eh_frame` is absent/limited. Risk: the important behavior is encoded in fixture provenance, not local assertions.

## `sources/elfutils/tests/run-backtrace-fp-core-i386.sh`
Purpose: i386 frame-pointer-only core backtrace wrapper via `check_core i386.fp`. It documents compilation with `-fno-omit-frame-pointer -fno-asynchronous-unwind-tables`. Integration role is fallback unwinding coverage for old/stripped CFI-poor binaries. Risk: helper-driven test with fixture assumptions baked into comments.

## `sources/elfutils/tests/run-backtrace-fp-core-ppc64le.sh`
Purpose: wrapper for PowerPC64LE frame-pointer fallback core tests using `check_core ppc64le.fp`. Dependencies and role mirror the other `fp` scripts. Integration role is architecture-specific coverage when unwind tables are intentionally absent. Risk: coverage details are opaque without reading `backtrace-subr.sh`.

## `sources/elfutils/tests/run-backtrace-fp-core-x86_64.sh`
Purpose: x86_64 frame-pointer fallback core test via `check_core x86_64.fp`. Comments document the intended “CFI compiled but disabled async unwind tables” shape of the fixture. Integration role is guarding against regressions in mixed frame-pointer/CFI unwind heuristics. Risk: fixture semantics are external and static.

## `sources/elfutils/tests/run-backtrace-native-biarch.sh`
Purpose: runs shared native backtrace checks against `backtrace-child-biarch`, gated by `ELFUTILS_DISABLE_BIARCH`. The key symbol is `check_native`, from `backtrace-subr.sh`. Integration role is verifying live unwinding of a biarch test binary. Risk: skips on disabled biarch support and exposes little local detail.

## `sources/elfutils/tests/run-backtrace-native-core-biarch.sh`
Purpose: biarch variant of native-core testing via `check_native_core backtrace-child-biarch`. Dependencies are the shared helper and a biarch fixture set. Integration role is replaying a core from the mixed-ABI test binary. Risk: same skip behavior and helper opacity as the previous script.

## `sources/elfutils/tests/run-backtrace-native-core.sh`
Purpose: standard native-core backtrace validation via `check_native_core backtrace-child`. It binds the generic helper to the normal test child binary. Integration role is baseline core replay coverage without architecture suffix indirection. Risk: all interesting assertions are centralized elsewhere.

## `sources/elfutils/tests/run-backtrace-native.sh`
Purpose: standard live-process backtrace validation via `check_native backtrace-child`. It is the simplest wrapper in the backtrace family. Integration role is baseline native unwinding smoke coverage. Risk: debugging failures requires the helper and fixture, not this script.

## `sources/elfutils/tests/run-bug1-test.sh`
Purpose: regression test for read/write mmap handling using `${abs_builddir}/rdwrmmap` on `testfile28` and `testfile29`. It runs the tool, then byte-compares each result with a `.rdwr` golden file. Integration role is low-level ELF mutation/mmap correctness. Risk: only two fixtures are covered and the bug context is not described here.

## `sources/elfutils/tests/run-buildid.sh`
Purpose: checks build-id extraction, including a no-section-header case. It feeds six fixtures into `${abs_builddir}/buildid` and compares exact strings, covering present IDs and `<no NT_GNU_BUILD_ID note>`. Integration role is note parsing correctness through both section headers and program headers. Risk: hardcoded hashes make fixture changes expensive; good study anchor for build-id-related tests nearby (`run-debugaltlink.sh`).

## `sources/elfutils/tests/run-compress-test.sh`
Purpose: exercises `elfcompress` conversions among uncompressed, GNU `.zdebug`, gABI zlib, and optionally zstd forms, then validates with `elflint`, `elfcmp`, size checks, and `readelf` header probes. Important symbols are `testrun_elfcompress_file()` and `testrun_elfcompress()`, which also pass merged-string-table variants through `${abs_top_builddir}/tests/elfstrmerge`. Integration role is end-to-end section compression format compatibility across ELF32/64 and endianness. Risks: expensive runtime, disabled under valgrind, depends on `stat -c%s`, optional `ELFUTILS_ZSTD`, and exact section-name/header conventions.

## `sources/elfutils/tests/run-copyadd-sections.sh`
Purpose: validates copying ELF files and in-place section insertion for both normal writes and mmap-backed writes. Key symbol is `test_copy_and_add()`, which runs `${abs_builddir}/elfcopy`, `${abs_builddir}/addsections`, `elfcmp`, and `readelf -S`, then checks `.extra` section counts across eight representative fixtures. Integration role is mutation correctness for different ELF classes, endianness, and ET_REL vs non-ET_REL layouts. Risk: mmap path only adds one section because of `mremap` growth limits, so coverage is intentionally narrower there.

## `sources/elfutils/tests/run-copymany-be32.sh`
Purpose: wrapper over `test-copymany-subr.sh` to stress repeated copy/addsection operations on big-endian 32-bit REL and non-REL fixtures. Important symbol is `test_copy_and_add`, sourced from the helper, and the script re-runs it on both original and `.copy` outputs. Integration role is iterative mutation coverage for a specific ABI slice. Risk: helper-defined logic is hidden, and this script mainly defines fixture choice.

## `sources/elfutils/tests/run-copymany-be64.sh`
Purpose: big-endian 64-bit version of the repeated copy/addsection stress test. It targets `testfile23` and `testfile27`, then their copied outputs. Integration role is the BE64 branch of the same mutation matrix. Risk: same helper opacity and fixture-coupling as the other `copymany` scripts.

## `sources/elfutils/tests/run-copymany-le32.sh`
Purpose: little-endian 32-bit repeated copy/addsection coverage using `testfile9` and `testfile`. It depends on `test-copymany-subr.sh` for all behavior. Integration role is LE32 iterative mutation testing. Risk: thin selector only.

## `sources/elfutils/tests/run-copymany-le64.sh`
Purpose: little-endian 64-bit repeated copy/addsection coverage via `testfile38` and `testfile10`. It extends the same helper-driven matrix to LE64 REL and non-REL files. Integration role is final quadrant in the copy-many matrix. Risk: no direct assertions beyond helper behavior.

## `sources/elfutils/tests/run-cu-dwp-section-info.sh`
Purpose: validates `${abs_builddir}/cu-dwp-section-info` output for DWARF package files (`.dwp`) in DWARF 4, DWARF 4 strict, and DWARF 5 forms. It checks per-CU/TU section contribution offsets and sizes for INFO, TYPES, ABBREV, LINE, LOCLISTS, STR_OFFSETS, MACRO, and RNGLISTS. Integration role is DWP index/section-contribution decoding correctness. Risks: highly fixture-specific hex offsets and mixed CU/TU cases make updates delicate.

## `sources/elfutils/tests/run-debugaltlink.sh`
Purpose: verifies `.gnu_debugaltlink` parsing with `${abs_builddir}/debugaltlink`. It compares exact filename/build-id mappings for several fixtures and one explicit “no section” case. Integration role is alternate-debug-file resolution metadata, complementary to build-id tests. Risk: output is fully hardcoded and tied to fixture hashes.

## `sources/elfutils/tests/run-debuginfod-IXr.sh`
Purpose: tests debuginfod include/exclude regex behavior plus regex-groom cleanup on RPM/TAR archives. Important configuration: `base=10100`, `-X 'hello2' -I 'hello'` on first run, then `-r -X '.*' -F -R` on rerun; it waits on metrics like `scanned_files_total` and `groomed_total{decision="stale"}`. Integration role is server-side indexing policy enforcement and database cleanup under changed include/exclude rules. Risks: very environment-dependent, metric-name dependent, and conditionally changes expectations when zstd RPMs are unavailable.

## `sources/elfutils/tests/run-debuginfod-archive-groom.sh`
Purpose: large end-to-end test of archive ingestion, source-reference extraction, and stale-artifact grooming. Key flow: start debuginfod, build a local test binary, import RPM/TAR trees, trigger rescans with `SIGUSR1`, compute expected source ref counts by unpacking RPMs and using `readelf --debug-dump=decodedline`, then delete a subtree and verify groomed-out buildids disappear while others remain fetchable. Integration role is exercising the debuginfod database lifecycle from indexing through deletion. Risks: depends on many external tools (`rpm2cpio`, `cpio`, `curl`, `ps`, `gcc`), metric stability, and archive corpus contents.

## `sources/elfutils/tests/run-debuginfod-archive-rename.sh`
Purpose: regression for renamed archive paths, ensuring repeated rescans do not leave unusable duplicate entries when files move. It loads RPMs, forces groom to drop fd cache, repeatedly renames `rhel7` directories with `mv`, rescans, then performs `archive_test` lookups and greps logs for relevant buildids/errors. Integration role is robustness of path-keyed archive records under filesystem renames. Risk: timing-sensitive by nature and relies on log inspection more than explicit DB checks.

## `sources/elfutils/tests/run-debuginfod-archive-test.sh`
Purpose: basic archive-serving test for RPM-backed source retrieval via debuginfod. It starts a server on `R`, imports RPM corpora, waits for scan completion, then runs `archive_test` for known buildids/path pairs across Fedora/RHEL variants. Integration role is the simplest positive-path archive extraction regression. Risks: expectations vary with zstd support and use fixed buildids/path canonicalization cases.

## `sources/elfutils/tests/run-debuginfod-artifact-running.sh`
Purpose: proves debuginfod can discover artifacts added after startup and that clients fetch executable, debuginfo, and source content correctly, including progress output and post-server cache reuse. Important steps: build `prog`/`prog2`, strip one into `prog.debug`, move them into the scan dir while the server is running, trigger rescans, then use `debuginfod-find` in several modes and inspect verbose/progress logs plus cached headers. Integration role is dynamic indexing plus client UX/caching behavior. Risks: depends on `gcc`, exact verbose strings, and local source-path canonicalization.

## `sources/elfutils/tests/run-debuginfod-client-profile.sh`
Purpose: sanity-checks shell profile integration scripts under strict shell error handling. It enables `set -e` and `set -o pipefail`, sources `${abs_top_builddir}/config/profile.sh`, then runs `fish` on `profile.fish`, skipping if fish is absent. Integration role is packaging/runtime environment setup rather than ELF logic. Risk: minimal functional depth; mostly catches syntax/runtime regressions in profile scripts.

## `sources/elfutils/tests/run-debuginfod-dlopen.sh`
Purpose: verifies debuginfod client-library dlopen hooks let elfutils resolve separate debuginfo automatically from a running local server. It builds a binary with a tricky filename (`p+r%o$g`), strips debug info into a separate file, indexes both, then runs `${abs_builddir}/debuginfod_build_id_find -e ... 1`. Integration role is dynamic debuginfo acquisition without explicit `debuginfod-find` CLI use. Risk: shell quoting around special characters is delicate and this test needs live compiler/server support.

## `sources/elfutils/tests/run-debuginfod-duplicate-urls.sh`
Purpose: regression for deduplicating repeated server URLs in client configuration. It starts a trivial server, runs `debuginfod-find -vvv` with a `DEBUGINFOD_URLS` list containing duplicates and one dead server, then asserts exactly two “duplicate url” notices. Integration role is client-side query planning and log hygiene. Risk: assertion is based on verbose text content rather than structured state.

## `sources/elfutils/tests/run-debuginfod-extraction-passive.sh`
Purpose: tests passive debuginfod mode sharing an already-indexed SQLite database. One active server indexes tar archives; a second `--passive` server opens the same DB, exposes results, and is checked to have no scan/groom/traverse metrics or threads, yet still answers `debuginfod-find`. Integration role is read-only serving from a shared index. Risks: assumes shared-SQLite behavior and uses negative checks on metrics/thread names, which are formatting-sensitive.

## `sources/elfutils/tests/run-debuginfod-extraction.sh`
Purpose: end-to-end archive extraction/indexing test across RPM, tar.xz, and tar.bz2 sources. It starts debuginfod with `-F -R -Z ... --scan-checkpoint=1`, imports corpora, uses metrics to verify counts, optionally dumps SQLite, then computes expected source-reference totals by unpacking RPMs and inspecting DWARF line tables. Integration role is core archive ingestion coverage for debuginfod. Risks: broad environmental dependencies and metric-based synchronization make it one of the heavier integration tests.

## `sources/elfutils/tests/run-debuginfod-fd-prefetch-caches.sh`
Purpose: tests debuginfod fd-cache and prefetch-cache limits, primarily the cap on prefetched file descriptors and the reuse path. Important configuration: `--fdcache-fds=1`, `--fdcache-prefetch-fds=1`, `--fdcache-prefetch=2`, metrics checks for `fdcache_prefetch_count` and `fdcache_op_count{op="prefetch_access"}`; a second mb-limit block is explicitly disabled as unreliable. Integration role is cache-eviction/resource-bound behavior inside debuginfod. Risks: metric-driven, tuned to small caps, and the disabled block documents known test instability.

## `sources/elfutils/tests/run-debuginfod-federation-link.sh`
Purpose: federation test where an upstream server cannot follow symlinks (`-U`) and a downstream server can for `L` only (`-L L`) while federating to upstream via `DEBUGINFOD_URLS`. It also exercises `.deb/.ddeb` indexing, forwarded headers (`User-Agent`, `X-Forwarded-For`), scheme-free URLs, parallel client queries, and symlink-resolution differences between the two servers. Integration role is debuginfod multi-server routing plus policy differences across tiers. Risks: large environmental surface, optional `bsdtar`, and multiple behaviors bundled into one script.

## `sources/elfutils/tests/run-debuginfod-federation-metrics.sh`
Purpose: federation test emphasizing metrics/CORS and HTTP accounting rather than just lookup success. It repeats the two-server topology, triggers successful and error requests, verifies CORS headers, checks many `/metrics` series (`http_responses_*`, `fdcache_*`, `error_count`, traversal/scan counters), validates 404 survival on reused client connections, and stresses concurrent archive extraction to observe `after_you` metrics. Integration role is observability and HTTP-service semantics for federated debuginfod. Risks: very brittle to metric renames/format changes and bundles many loosely related assertions.

## `sources/elfutils/tests/run-debuginfod-federation-sqlite.sh`
Purpose: another federation scenario, focused on SQLite-backed persistence and clean shutdown behavior. It sets up upstream/downstream servers, exercises `.deb` federation, repeated client lookups, bad API requests, 404 reuse, concurrent requests, explicit groom/scan signals, orderly `SIGINT` shutdown, cache-backed post-shutdown lookup, and greps logs for new-style status lines. Integration role is long-lived database behavior plus federation correctness across restarts and cached clients. Risks: very integration-heavy and failure diagnosis can be difficult because many behaviors are chained.

## `sources/elfutils/tests/run-debuginfod-file.sh`
Purpose: tests `file://` URLs in debuginfod client lookup without any server. It creates a mock buildid tree, confirms failure when `DEBUGINFOD_URLS` is empty, then success when set to `file://${PWD}/mocktree/`. Integration role is local filesystem transport support in the debuginfod client. Risk: covers only the `source` endpoint and a single path layout.

## `sources/elfutils/tests/run-debuginfod-find-metadata.sh`
Purpose: validates metadata search APIs and CLI output using `jq` and federated upstream/downstream servers. It requires `curl`, `jq`, and `pkg-config json-c libcurl`, then checks `debuginfod-find metadata` for `glob`, `buildid`, and `file` queries, tests `/metadata` web API output, confirms CORS on the downstream server, and verifies incomplete results when one upstream URL is bad. Integration role is structured metadata discovery, not artifact download. Risks: extra tooling requirements are strict, JSON schema is asserted directly, and completeness semantics depend on partial upstream failure.

## `sources/elfutils/tests/run-debuginfod-homesite.sh`
Purpose: checks root/home-page serving behavior with `--home-html` and `--home-redirect`. Using `socat`, it verifies that a missing HTML file still yields headers plus version text, and that a valid `home.html` body is served alongside a `Location:` header. Integration role is debuginfod’s user-facing root endpoint, not buildid APIs. Risk: raw HTTP output matching is simple but sensitive to response formatting.

## `sources/elfutils/tests/run-debuginfod-ima-verification.sh`
Purpose: validates IMA signature verification on RPM-delivered artifacts, including both a normal RPM path and a `--koji-sigcache` path. Important configuration: `DEBUGINFOD_URLS="ima:$IMA_POLICY http://127.0.0.1:$PORT..."`, `DEBUGINFOD_IMA_CERT_PATH`, optional in-test resigning via `rpmsign`/`gpg`/`openssl`, corruption with `dd`, missing-file-signature handling, and metrics check for `ima-sigs-extracted`. Integration role is security enforcement for signed archive content. Risks: heavy external dependencies, many host-version conditions, and the signing branch is disabled with `false`, so most environments use presigned fixtures only.

## `sources/elfutils/tests/run-debuginfod-longsource.sh`
Purpose: regression for very long source paths fetched from archive-backed debuginfod. It indexes `bighello.tar`, triggers a second scan, then downloads both a short source file and a deeply nested long-path header for a known buildid. Integration role is path-length handling in source lookups and extraction. Risk: mostly a smoke test; it does not inspect file contents beyond successful fetch.

## `sources/elfutils/tests/run-debuginfod-malformed.sh`
Purpose: ensures client cache cleaning does not delete unrelated malformed files/directories while still pruning valid stale cache entries. After indexing a stripped binary, it plants bogus cache entries, creates an old-format buildid directory, forces aggressive cleaning via `cache_clean_interval_s` and `max_unused_age_s`, then checks malformed files survive but the valid stale directory is removed. Integration role is client-cache hygiene and robustness against unexpected filesystem contents. Risks: uses mtime-based behavior and direct cache-path assumptions.

## `sources/elfutils/tests/run-debuginfod-negative-cache.sh`
Purpose: tests negative-result caching for missing debuginfo. It queries an invalid buildid, checks that an empty cache file is created, confirms a second query does not increase the server’s 404 transfer-bytes metric, then expires `cache_miss_s` and verifies the metric increments on the next retry. Integration role is avoiding redundant failing network traffic. Risk: depends on precise cache-file naming and metrics semantics.

## `sources/elfutils/tests/run-debuginfod-no-urls.sh`
Purpose: ensures debuginfod server startup without any indexed paths is legal. It launches the server with `-F -U -d :memory: -p $PORT1 -L -F`, waits for one traverse cycle and zero pending/busy scans, then cleanly interrupts it. Integration role is empty-configuration robustness. Risk: very small coverage footprint; mostly a startup smoke test.

## `sources/elfutils/tests/run-debuginfod-percent-escape.sh`
Purpose: regression for percent-encoding special characters in source-path URLs. It builds a file with `+`, `$`, `#`, and `^` in the name, indexes it, invokes `debuginfod-find -vvv source ...`, and greps verbose output for the expected encoded path fragment `F/p%2B%2Br%24%23o%5E%5Eg.c`. Integration role is correct URL escaping between client and server. Risk: assertion is log-text based and uses special-character shell quoting heavily.

## `sources/elfutils/tests/run-debuginfod-query-retry.sh`
Purpose: tests client retry count on failed queries. It points `DEBUGINFOD_URLS` at an unroutable address, sets `DEBUGINFOD_RETRY_LIMIT=10`, greps stderr for “Retry failed query”, and requires exactly ten matches. Integration role is client resilience policy under network failure. Risk: only retry-loop counting is tested, not backoff timing or mixed-server behavior.

## `sources/elfutils/tests/run-debuginfod-regex.sh`
Purpose: regression for `--regex-groom` include/exclude behavior on an existing database backup. It first populates a DB with one indexed program/debug pair, then restarts debuginfod on the backup with `--regex-groom --include="^$" --exclude=".*"` and verifies groom metrics drop all tracked file/archive/buildid counts to zero. Integration role is database pruning driven by regex policy rather than live rescans. Risk: assertions are entirely metric-based and assume a specific internal statistic naming scheme.
