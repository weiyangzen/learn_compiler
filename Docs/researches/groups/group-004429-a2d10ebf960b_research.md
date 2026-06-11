## `sources/bpf-next/tools/lib/perf/include/perf/event.h`
Defines libperf’s user-space view of perf ring-buffer records and file-format records, centered on `union perf_event` plus many ABI-shaped `struct perf_record_*` payloads. Key integration points are Linux UAPI headers (`linux/perf_event.h`, `linux/bpf.h`), versioned schedstat includes, flexible-array records, packed CPU-map encoding, and helpers like `event_contains()` / `perf_record_header_attr_id()`; the main risk is strict layout/size compatibility, especially around `header.size`, unions, packed structs, variable-length tails, and architecture-independent serialization.

## `sources/bpf-next/tools/lib/perf/include/perf/evlist.h`
Public API for `perf_evlist`, a container/orchestrator over multiple `perf_evsel` instances, exposing lifecycle (`new/delete/open/close`), enable/disable, mmap/poll, leader assignment, and iteration macros. It depends on opaque `perf_evsel`, CPU/thread maps, and `perf_mmap`; study this as the higher-level coordination layer above per-event handles, with correctness depending on map setup and leader/group semantics done elsewhere.

## `sources/bpf-next/tools/lib/perf/include/perf/evsel.h`
Public API for a single perf event selector plus readback shape `struct perf_counts_values`, which normalizes `val/ena/run/id/lost` results across read formats. Important symbols are open/close, mmap access, per-CPU/thread enable/disable, accessors for maps/attrs, and `perf_counts_values__scale()`; integration risk is that callers must align expectations with kernel `read_format` and with whether mmap-based fast reads are available.

## `sources/bpf-next/tools/lib/perf/include/perf/mmap.h`
Small public API for consuming perf ring buffers: initialize a read pass, fetch `union perf_event` records, acknowledge consumption, and finish the pass. It depends on opaque `perf_mmap` and the record definitions in `perf/event.h`; this is the user-facing entry point into the more complex ring-buffer logic implemented in `mmap.c`.

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v15.h`
Macro-driven field list for schedstat v15 CPU/domain payloads, intended to be included multiple times under different macro definitions to generate structs or derived views. Its integration role is ABI schema definition rather than executable logic; risk is entirely version/layout drift and consumers needing to keep macro contracts (`CPU_FIELD`, `DOMAIN_FIELD`, optional derived/category macros) consistent.

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v16.h`
Same pattern as v15, but with reordered domain categories and a small naming difference in a derived metric (`newidle_lb_avg_count` here). This file is effectively a versioned schema fragment used by `event.h`; study it comparatively to understand which schedstat fields changed between versions and where downstream formatters/parsers may need version switches.

## `sources/bpf-next/tools/lib/perf/include/perf/schedstat-v17.h`
Version 17 schema expands imbalance tracking into load/util/task/misfit components for busy/idle/newidle cases, increasing semantic detail versus v15/v16. Integration is again via macro expansion into record structs; risk is that tooling assuming old single `*_imbalance` fields will misread newer records unless it gates on `version`.

## `sources/bpf-next/tools/lib/perf/include/perf/threadmap.h`
Public API for thread maps: constructors, PID getters/setters, lookup by PID, comm access, size query, and refcounted get/put. It is a lightweight companion to CPU maps used by `evsel`/`evlist`; callers must respect opaque ownership and not assume storage details from the header alone.

## `sources/bpf-next/tools/lib/perf/internal.h`
Internal logging shim declaring `libperf_print()` and severity macros (`pr_err` through `pr_debug3`) that prepend `"libperf: "`. It depends on `perf/core.h` for log-level enums and is the common diagnostics surface for C sources; risk is minimal, but it is part of the library’s internal observability contract.

## `sources/bpf-next/tools/lib/perf/lib.c`
Implements exact-length I/O helpers around `read`, `write`, and `pread`, plus global `page_size`. Core logic is `ion()` looping on partial transfers/EINTR and asserting full progress with `BUG_ON`; integration is low-level support code for the library, with risks around returning raw short-read/EOF conditions and using kernel-style fatal assertions in user space.

## `sources/bpf-next/tools/lib/perf/libperf.map`
ELF symbol version script exporting the intended `LIBPERF_0.0.1` ABI and hiding everything else via `local: *;`. This is the hard public ABI boundary for libperf; study it together with headers to see which APIs are stable/exported, and note any mismatch risk if a header declaration is added without updating the map.

## `sources/bpf-next/tools/lib/perf/mmap.c`
Main perf ring-buffer implementation: mapping/unmapping, refcounting, overwrite vs non-overwrite consumption, event extraction across wraparound, and fast self-read of PMU counters from the metadata page. Important symbols are `perf_mmap__read_init/read_event/read_done/consume`, architecture-specific `read_perf_counter()`/`read_timestamp()` helpers, and `perf_mmap__read_self()`; major risks are concurrency with kernel-updated heads, wraparound copy correctness, overwrite-buffer truncation handling, and architecture-specific PMU counter quirks.

## `sources/bpf-next/tools/lib/perf/tests/main.c`
Minimal test runner wiring the four test groups and recording global verbosity/failure counters from `internal/tests.h`. Its integration role is simply suite aggregation; behavior depends on the `__T` macros and test helpers not shown here.

## `sources/bpf-next/tools/lib/perf/tests/test-cpumap.c`
Basic smoke test for CPU-map construction, refcounting, and iteration over online CPUs. It depends on libperf init/logging and the cpumap API; coverage is intentionally shallow, mainly checking that “any CPU” and “online CPUs” constructors work and that iteration does not return `-1` for real CPUs.

## `sources/bpf-next/tools/lib/perf/tests/test-evlist.c`
Broader integration tests for `perf_evlist`: grouped software counters by CPU/thread, enable/disable behavior, mmap-based tracepoint capture for a child or system-wide CPUs, and multiplexing accuracy/scaling. Dependencies span cpumap/threadmap/evsel/evlist/mmap, tracefs/sysfs lookup, affinity control, and `internal/evsel.h`; risks/study points are privilege/kernel-environment sensitivity, timing-dependent counts, and assumptions about tracepoint availability and system noise.

## `sources/bpf-next/tools/lib/perf/tests/test-evsel.c`
Per-event tests covering CPU/thread counting, delayed enable, mmap metadata access for userspace RDPMC-style reads, and permutations of `read_format` in single and grouped cases. Integration depends on hardware/software PMU support and direct internal `leader` manipulation from `internal/evsel.h`; risk is high environment dependence, especially for `cap_user_rdpmc`, aarch64 `config1`, and older kernels where some read formats are skipped.

## `sources/bpf-next/tools/lib/perf/tests/test-threadmap.c`
Exercises thread-map allocation, refcounting, default PID initialization, mutation, and size reporting for dummy and explicit arrays. It is a focused ownership/data-shape test for `threadmap.c`; missing coverage includes `comm` handling and `idx` lookup behavior.

## `sources/bpf-next/tools/lib/perf/tests/tests.h`
Simple declarations for the four test entry points. It only provides compile-time coupling among test sources and carries no runtime logic or special risks.

## `sources/bpf-next/tools/lib/perf/threadmap.c`
Implements the refcounted thread-map container with realloc-backed flexible storage, PID assignment, optional `comm` ownership, lookup by PID, and delete-on-last-put semantics. Important details are `perf_thread_map__realloc`, `perf_thread_map__new_array/new_dummy`, and freeing each `comm` on delete; risks are manual memory ownership, asserts/WARNs on refcount misuse, and the implicit `NULL map => dummy single thread` convention in `nr/pid/idx`.

## `sources/bpf-next/tools/lib/perf/xyarray.c`
Implements a small zero-initialized 2D array helper storing geometry (`max_x`, `max_y`, `row_size`, `entry_size`, `entries`) and contiguous contents. It depends on `internal/xyarray.h` and `linux/zalloc.h`; integration role is generic storage for other libperf internals, with straightforward risks around integer multiplication sizing and callers respecting bounds.

## `sources/bpf-next/tools/lib/python/__init__.py`
Empty package marker for the Python helper library tree. It has no logic; its role is enabling package imports.

## `sources/bpf-next/tools/lib/python/abi/__init__.py`
Empty package marker for ABI parsing utilities. No behavior is visible here.

## `sources/bpf-next/tools/lib/python/abi/abi_parser.py`
Core ABI-document parser that walks `Documentation/ABI`, tokenizes tagged sections (`What`, `Description`, etc.), builds symbol/file reference tables, emits enriched text/ReST, and supports duplicate checks plus regex search. Important integration points are `AbiDebug`, `ABI_DIR`, file walking, per-file parser state stored on a `Namespace`, and cross-reference generation into docs; main risks are parser permissiveness around malformed tags/indentation, key collision handling via seeded suffixes, and the heavy reliance on regex/state-machine behavior for ABI doc correctness.

## `sources/bpf-next/tools/lib/python/abi/abi_regex.py`
Extends `AbiParser` by converting `/sys...` ABI “What” entries into searchable regexes and grouping them by suffix-like subkeys to reduce search cost. Important symbols are `re_whats`, `regex_append()`, `get_regexes()`, and optional `search_string`; risk is regex over/under-matching from heuristic rewrites and subgroup selection, especially for wildcard-heavy ABI names.

## `sources/bpf-next/tools/lib/python/abi/helpers.py`
Shared constants and debug-bit definitions for the ABI tools, notably `ABI_DIR` and `AbiDebug` flags plus human-readable `DEBUG_HELP`. It is pure configuration, and its integration role is to keep CLI/debug behavior synchronized across parser/search code.

## `sources/bpf-next/tools/lib/python/abi/system_symbols.py`
Scans live sysfs-like trees, builds a path/link graph, and checks which runtime nodes are undocumented by matching them against ABI-derived regex groups, optionally in parallel with chunked work distribution. Important dependencies are `AbiRegex` behavior, `concurrent.futures`, and filesystem traversal rules; risks are performance/memory tradeoffs, incomplete matching for aliases/wildcards, and environment-specific false positives because undocumented nodes are common in sysfs.

## `sources/bpf-next/tools/lib/python/feat/parse_features.py`
Parses `Documentation/features/**/arch-support.txt` files into structured feature tables and emits several ReST/text report formats (per-arch, per-feature, matrix, terse list). Key configuration is the expected comment/table syntax and `status_map` sort order; risks are format fragility, global width bookkeeping affecting output layout, and only shallow validation beyond presence of required sections.

## `sources/bpf-next/tools/lib/python/jobserver.py`
Utility for cooperating with GNU make’s POSIX jobserver by claiming available tokens, exposing `PARALLELISM`, and running subprocesses without exceeding the parent build’s job budget. Important symbols are `JobserverExec.open/close/run`, MAKEFLAGS parsing, FIFO vs fd handling, and token return on exit; risks are subtle protocol breakage if descriptors are malformed or if writes back to the jobserver fail.

## `sources/bpf-next/tools/lib/python/kdoc/__init__.py`
Empty package marker for kernel-doc tooling. No executable content is present.

## `sources/bpf-next/tools/lib/python/kdoc/c_lex.py`
Tokenizer and nested-match utility layer for kernel-doc’s C parsing: it defines token kinds (`CToken`), a regex-based lexer (`CTokenizer`), backreference-aware replacement support (`CTokenArgs`), and balanced-delimiter matching/substitution via `CMatch`. It depends on `KernRe` and logging; this is parser infrastructure with notable risk in regex/token edge cases, delimiter-balance heuristics, and transform correctness when rewriting macro-heavy C.

## `sources/bpf-next/tools/lib/python/kdoc/enrich_formatter.py`
Custom `argparse.HelpFormatter` that preserves manual line breaks and adds light TTY-aware emphasis for backtick-quoted fragments and positional arguments. Its integration role is CLI UX polish for Python tools; risk is low and mostly around assumptions about ANSI-capable terminals.

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_files.py`
High-level orchestration for kernel-doc processing across many files: recursive source discovery, parser/output configuration (`KdocConfig`), optional YAML test-file emission, export-symbol collection, and filtered message generation. It depends on `KernelDoc`, `OutputFormat`, transforms, and optional YAML helpers; risks include environment-driven behavior (`KBUILD_VERBOSE`, `KCFLAGS`, `SRCTREE`), cached state across files, and split responsibility between full parse and export-only passes.

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_item.py`
Small data container representing one parsed kernel-doc item, holding section/parameter metadata plus passthrough “other_stuff”. It is integration glue between parser and output layers; the main study point is its hybrid structured/dict-like design, which preserves legacy flexibility at the cost of looser typing.

## `sources/bpf-next/tools/lib/python/kdoc/kdoc_output.py`
Output backend framework for kernel-doc, with `OutputFormat` base filtering logic plus concrete `RestFormat` and `ManFormat` renderers that transform parsed symbols into ReST or troff/manpage text. Important dependencies are `KernelDoc` conventions, many regex-based inline highlight transforms, symbol filtering modes, and formatter-specific table/code-block handling; major risks are output correctness in edge-case markup, coupling to parser field names, and extensive regex rewriting that can mis-handle unusual C/type references.
