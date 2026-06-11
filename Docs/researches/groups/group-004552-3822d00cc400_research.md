## `sources/bpf-next/tools/perf/util/evsel.c`
- Purpose: core implementation of `struct evsel`, perf’s high-level event selector wrapper around `perf_evsel`. It owns event naming, config-term application, open/close/read lifecycle, sample parsing, fallback/error handling, and feature detection against kernel/PMU capabilities.
- Important symbols/config:
  - Object extension hook: `perf_evsel__object`, `evsel__object_config()`, `evsel__init()`, `evsel__exit()`.
  - Sample-layout logic: `__evsel__sample_size()`, `evsel__calc_id_pos()`, `evsel__set_sample_bit()`, `evsel__set_sample_id()`.
  - Event creation/cloning: `evsel__new_idx()`, `evsel__clone()`, `evsel__newtp_idx()`.
  - Event naming/aliasing: `evsel__name()`, hardware/software/cache tables, modifier suffix handling.
  - Recording config: `evsel__config()`, `evsel__config_callchain()`, `evsel__apply_config_terms()`, `evsel__set_config_if_unset()`.
  - Open/read path: `evsel__prepare_open()`, `evsel__open_cpu()`, `evsel__read_counter()`, `evsel__read_group()`.
  - Sample decode: `evsel__parse_sample()`, `perf_evsel__parse_id_sample()`, overflow guards.
  - Compatibility/fallback: `evsel__detect_missing_features()`, `evsel__fallback()`, `evsel__open_strerror()`.
- Dependencies: deeply coupled to `evlist`, PMU metadata (`pmu.h`, `pmus.h`), callchain parsing, BPF counters/filters, `perf_event_open`, libtraceevent, tool/hwmon/drm PMU backends, `xyarray`, `hashmap`, and session/environment APIs.
- Integration role: this is the main bridge between parsed perf events and kernel perf ABI. Most higher-level perf commands rely on it to normalize per-event policy before opening FDs and to decode returned records consistently.
- Risks:
  - Very stateful; correctness depends on subtle ordering between global opts, per-event config terms, missing-feature probes, and retries.
  - Sample parsing is ABI-sensitive; any mismatch between `sample_type/read_format` and actual record layout can corrupt decoding despite overflow checks.
  - Feature probing mutates global `perf_missing_features`; behavior is process-global and may hide per-PMU nuance.
  - `evsel__tp_format()` appears to use `PTR_ERR(evsel->tp_format)` after `tp_format` was probed, which is worth auditing.
- Study notes:
  - Read in layers: construction/cloning, config application, open fallback loop, then sample parsing.
  - Track how `sample_type`, `read_format`, and `sample_size/id_pos/is_pos` move together.
  - Group handling, hybrid CPU map remapping, and off-CPU special parsing are non-obvious hotspots.

## `sources/bpf-next/tools/perf/util/evsel.h`
- Purpose: public/local declaration surface for perf’s extended event selector abstraction.
- Important symbols/config:
  - `struct evsel` extends `struct perf_evsel` with naming, grouping, counts, BPF integration, tool-event state, sample synthesis flags, PMU pointer, and fallback/open metadata.
  - `struct perf_missing_features` centralizes probed kernel capability gaps.
  - Inline helpers cover CPU access, group membership, dummy/BPF/clock/offcpu/hybrid checks, branch/callchain presence, and leader traversal.
  - Iteration macros: `for_each_group_member*`, `for_each_group_evsel*`.
- Dependencies: `internal/evsel.h`, `perf/evsel.h`, PMU headers, `symbol_conf`, perf ABI headers.
- Integration role: the struct layout is the contract shared across perf util modules; many behaviors in `evsel.c`, stat/report code, and PMU backends depend on these fields existing and being copied/freed correctly.
- Risks:
  - The anonymous grouped field block makes lifetime management easy to miss; `evsel__clone()`/`evsel__exit()` must stay aligned with struct changes.
  - Multiple booleans encode open/runtime state; misuse can cause hard-to-debug behavior changes.
- Study notes:
  - Use this header as the field map while reading `evsel.c`.
  - Pay attention to which fields are parse-time inputs versus runtime/open-time outputs.

## `sources/bpf-next/tools/perf/util/evsel_config.h`
- Purpose: defines per-event configuration terms collected during event parsing and later applied by `evsel__config()`.
- Important symbols/config:
  - `enum evsel_term_type` enumerates supported per-event overrides such as period/freq/time/callgraph/branch/AUX/config-bit tracking/ratio-to-prev.
  - `struct evsel_config_term` stores term kind, value union, `weak` override semantics, and `free_str` ownership.
  - `evsel__get_config_term()` macro maps friendly names to enum values.
- Dependencies: linked-list infrastructure and `evsel.c` application logic.
- Integration role: decouples parser-time syntax handling from later attr materialization.
- Risks:
  - Union-based storage requires exact term/type matching.
  - `weak` semantics are subtle and interact with global CLI options.
- Study notes:
  - Cross-reference each enum arm with the switch in `evsel__apply_config_terms()`.

## `sources/bpf-next/tools/perf/util/evsel_fprintf.c`
- Purpose: formatting helpers for printing event selectors and symbol/callchain sample locations.
- Important symbols/config:
  - `evsel__fprintf()` prints grouped events, verbose attr dumps, freq/period summaries, and tracepoint field names.
  - `sample__fprintf_callchain()` renders callchain cursor nodes with optional IP, symbol, DSO, offsets, srcline, and stop-list truncation.
  - `sample__fprintf_sym()` prints either a callchain or a single symbolized location.
- Dependencies: `evlist`, `evsel`, `perf_event_attr__fprintf`, callchain cursor APIs, symbol/map/dso/srcline helpers, optional libtraceevent.
- Integration role: shared presentation layer for `perf evlist`, report-like views, and diagnostics.
- Risks:
  - Output behavior depends heavily on bitflag combinations; missing cursor/map/symbol cases must remain graceful.
  - Deferred callchain cookie rendering is specialized and easy to regress.
- Study notes:
  - The formatting code is mostly presentation, but it reveals expected invariants for callchain cursor population and `evsel__tp_format()` availability.

## `sources/bpf-next/tools/perf/util/evsel_fprintf.h`
- Purpose: declarations and print-option flags for `evsel_fprintf.c`.
- Important symbols/config:
  - `struct perf_attr_details` controls event-group, verbose, freq, and trace-field printing.
  - `EVSEL__PRINT_*` flags define orthogonal symbol/callchain rendering options.
  - Exposes `perf_event_attr__fprintf()` callback shape.
- Dependencies: standard I/O types plus forward declarations for perf symbolization types.
- Integration role: lightweight API boundary for callers formatting events or sample locations.
- Risks:
  - Flag interactions are not validated here; callers must compose meaningful combinations.
- Study notes:
  - Read alongside `sample__fprintf_callchain()` to understand which flags affect indentation versus payload.

## `sources/bpf-next/tools/perf/util/evswitch.c`
- Purpose: implements “switch-on/switch-off” event gating used to discard samples outside a region delimited by named events.
- Important symbols/config:
  - `evswitch__discard()` toggles `discarding` state when designated `on`/`off` events arrive and optionally hides the boundary events themselves.
  - `evswitch__init()` resolves configured event names to `evsel*` via `evlist__find_evsel_by_str()`.
- Dependencies: `evlist`, `evsel`, standard error reporting.
- Integration role: small control-plane utility for perf views that only want samples after/before certain trigger events.
- Risks:
  - Behavior depends on event identity, not merely name text, after initialization.
  - If both on/off are set, initial `discarding` state comes from `on_name` presence.
- Study notes:
  - Simple state machine; easiest understood by tracing `discarding` transitions.

## `sources/bpf-next/tools/perf/util/evswitch.h`
- Purpose: public definition of the event-switch filter state plus CLI option macro.
- Important symbols/config:
  - `struct evswitch` stores resolved `on/off` evsels, original names, current discard mode, and whether to show boundary events.
  - `OPTS_EVSWITCH` injects three CLI options: `--switch-on`, `--switch-off`, `--show-on-off-events`.
- Dependencies: parse-options style macros are assumed from surrounding perf CLI code.
- Integration role: header-only interface for commands that expose this gating feature.
- Risks:
  - Macro assumes option parser context and can silently couple this header to perf’s option infrastructure.
- Study notes:
  - Useful as the configuration surface; behavior lives entirely in `evswitch.c`.

## `sources/bpf-next/tools/perf/util/expr.c`
- Purpose: expression parser/runtime support for perf metrics, including identifier tracking, value accumulation, lazy metric references, literals, and event-existence probes.
- Important symbols/config:
  - `struct expr_id_data` distinguishes raw values, metric references, and resolved reference values.
  - Hash-backed identifier sets/maps: `ids__new/free/insert/union`.
  - Context mutation: `expr__add_id*()`, `expr__add_ref()`, `expr__del_id()`.
  - Resolution path: `expr__resolve_id()` recursively computes referenced metrics via `expr__parse()`.
  - Parser entrypoints: `expr__parse()`, `expr__find_ids()`, internal `__expr__parse()` using flex/bison scanners.
  - Runtime helpers: `expr__get_literal()`, `expr__has_event()`, `expr__strcmp_cpuid_str()`.
- Dependencies: generated parser/lexer (`expr-bison.h`, `expr-flex.h`), `metricgroup`, `evlist`/`parse_event`, tool PMU runtime reads, local `hashmap`, CPUID helpers.
- Integration role: central metric-expression engine for perf stat/metric evaluation and dependency discovery.
- Risks:
  - Recursive reference resolution mutates `kind` to `REF_VALUE`; cycles rely on parser failure behavior rather than explicit cycle detection.
  - `ids__union()` frees both maps on insertion error, so callers must treat failure as consuming inputs.
  - `expr__has_event()` constructs a temporary `evlist` and parses candidate events, which is relatively expensive and parser-coupled.
- Study notes:
  - Separate “find ids” mode from “evaluate expression” mode; `compute_ids` changes parser semantics significantly.
  - The hashmap stores owned keys/data, but reference payload strings deliberately alias PMU event metadata.

## `sources/bpf-next/tools/perf/util/expr.h`
- Purpose: public API for metric expression parsing and identifier management.
- Important symbols/config:
  - `struct expr_scanner_ctx` carries parser runtime knobs like CPU list, runtime mode, system-wide mode, and test mode.
  - `struct expr_parse_ctx` owns the identifier hashmap plus scanner context.
  - Declares all add/get/resolve/parse helpers and value accessors.
- Dependencies: forward declarations only; implementation details remain in `expr.c`.
- Integration role: minimal interface used by metricgroup/stat code and parser glue.
- Risks:
  - Header exposes `struct expr_id_data` only opaquely, so callers must use helpers rather than inspect internals.
- Study notes:
  - Good starting point before digging into the flex/bison grammar, if that is studied later.

## `sources/bpf-next/tools/perf/util/find-map.c`
- Purpose: tiny helper to locate an executable private mapping by name in `/proc/self/maps`.
- Important symbols/config:
  - `find_map(void **start, void **end, const char *name)` scans for `r-xp` mappings and returns `0` on found, nonzero on not found, `-1` on open failure.
- Dependencies: `/proc/self/maps` text format, `sscanf`, prefix string comparison.
- Integration role: utility for code needing address bounds of a mapped object in the current process.
- Risks:
  - Static function suggests intended inclusion into another compilation unit rather than standalone linkage.
  - Fixed `line[128]` may truncate long map lines, though the prefix fields parsed are early.
  - Name matching is prefix-only on the path segment.
- Study notes:
  - ABI sensitivity is low, but `/proc/self/maps` parsing assumptions are Linux-specific.

## `sources/bpf-next/tools/perf/util/fncache.c`
- Purpose: process-global cache for file readability checks to avoid repeated `access()` calls.
- Important symbols/config:
  - Global lazy singleton `fncache` initialized with `pthread_once`.
  - `lookup_fncache()`, `update_fncache()`, `file_available()`.
  - Hash/equality use string hash and `strcmp`.
- Dependencies: local `hashmap`, pthread one-time init, `access()`.
- Integration role: shared micro-optimization for code paths probing many candidate files.
- Risks:
  - Cache has no eviction and no invalidation; stale results persist for process lifetime.
  - Underlying hashmap is not thread-safe beyond one-time initialization; concurrent reads/writes after init are unprotected.
- Study notes:
  - Despite the comment, bounded usage must be ensured by callers; otherwise this is an unbounded global cache.

## `sources/bpf-next/tools/perf/util/fncache.h`
- Purpose: declaration for filename availability caching API.
- Important symbols/config:
  - Single exported helper: `file_available(const char *name)`.
- Dependencies: none beyond C type defaults.
- Integration role: intentionally tiny public surface.
- Risks:
  - Header lacks SPDX and standard includes, relying on includers for `bool`.
- Study notes:
  - Simplicity hides the global, sticky-cache semantics from callers.

## `sources/bpf-next/tools/perf/util/ftrace.h`
- Purpose: shared state definition for perf ftrace functionality, including latency profiling and graph/filter configuration.
- Important symbols/config:
  - `struct perf_ftrace` aggregates target selection, tracer name, multiple function/event filter lists, profile hash, buffer sizing, inheritance, time units, latency histogram configuration, and function-graph options.
  - `struct filter_entry` is the list payload for named filter collections.
  - Conditional BPF latency API: real declarations under `HAVE_BPF_SKEL`, stubbed `-1` inline fallbacks otherwise.
  - `NUM_BUCKET` defines histogram size.
- Dependencies: `target.h`, list API, `hashmap`, optional BPF skeleton support.
- Integration role: configuration/state hub for commands implementing ftrace and BPF-backed latency views.
- Risks:
  - Header only; lifecycle/ownership rules for the many lists and `profile_hash` are not visible here.
  - Typo in forward declaration `struct hashamp;` is suspicious though harmless if unused.
- Study notes:
  - This file is mostly a data contract; real behavior needs matching implementation files not shown here.

## `sources/bpf-next/tools/perf/util/genelf.c`
- Purpose: generates a minimal ELF image for JITed code, including `.text`, symbol tables, build-id, and optional unwind/debug sections.
- Important symbols/config:
  - Static section-name string table and minimal two-entry `symtab`.
  - `blake2s_update_tagged()` hashes code/symtab/strtab with tagged prefixes to build a reproducible GNU build-id.
  - `jit_add_eh_frame_info()` emits `.eh_frame` and `.eh_frame_hdr`.
  - `jit_write_elf()` is the main constructor.
- Dependencies: libelf ABI, architecture/endian macros from `genelf.h`, BLAKE2s, jitdump debug/unwind payload layout, optional libdw debug augmentation.
- Integration role: converts runtime JIT metadata into ELF artifacts consumable by perf’s symbolization/unwinding pipeline.
- Risks:
  - Several section indexes (`e_shstrndx`, `sh_link`) are hard-coded and depend on exact section creation order.
  - `load_addr` is unused in the base path except optional debug generation.
  - Symbol table and note buffers are static/global, so reentrancy/thread-safety is weak.
- Study notes:
  - Study section ordering carefully; debug/unwinding options change indices.
  - This code is ABI-heavy: libelf return checks and section header fields matter more than general C structure.

## `sources/bpf-next/tools/perf/util/genelf.h`
- Purpose: architecture/endian abstraction layer and API declaration for JIT ELF generation.
- Important symbols/config:
  - `jit_write_elf()` and conditional `jit_add_debug_info()`.
  - Compile-time architecture selection maps host arch macros to ELF machine/class constants.
  - `GEN_ELF_ENDIAN` derives target endianness from compiler macros.
  - 32/64-bit libelf type/function macro remapping.
  - `GEN_ELF_TEXT_OFFSET` places `.text` immediately after ELF and program headers, aligned to 16.
- Dependencies: libelf types via includers, Linux math alignment macro.
- Integration role: makes `genelf.c` portable across perf-supported host architectures.
- Risks:
  - Host-architecture selection means emitted ELF matches the build host, not an arbitrary target.
  - Unsupported architectures fail at compile time.
- Study notes:
  - Useful reference for how perf abstracts libelf’s 32/64-bit API split.

## `sources/bpf-next/tools/perf/util/genelf_debug.c`
- Purpose: emits DWARF `.debug_line`, `.debug_info`, and `.debug_abbrev` sections for JITed code from jitdump debug entries.
- Important symbols/config:
  - `buffer_ext` dynamic byte-buffer helper with doubling growth.
  - DWARF header structs: `debug_line_header`, `compilation_unit_header`.
  - LEB128 emitters and opcode builders (`emit_*` helpers).
  - `emit_lineno_info()` encodes the DWARF line-state machine from `debug_entry` records.
  - `jit_process_debug_info()` normalizes addresses relative to `code_addr`.
  - `jit_add_debug_info()` appends debug sections to an existing ELF.
- Dependencies: libelf, DWARF constants, jitdump `debug_entry` layout, Linux `zalloc`.
- Integration role: optional debug augmentation path used by `jit_write_elf()` when richer source correlation is available.
- Risks:
  - DWARF generation is hand-rolled and only targets a narrow DWARF2/32-bit CU-header model.
  - `jit_process_debug_info()` mutates input debug entries in place by subtracting `code_addr`.
  - Buffer code uses raw pointer arithmetic on `void *`, relying on GNU C extensions.
- Study notes:
  - Best understood as a serializer for a constrained jitdump-to-DWARF mapping, not a general DWARF library.
  - The “repeated filename marker” handling is a perf/jitdump-specific optimization.

## `sources/bpf-next/tools/perf/util/hashmap.c`
- Purpose: generic non-thread-safe hashmap implementation adapted from libbpf style, supporting pointer-or-integer keys/values and multiple insertion strategies.
- Important symbols/config:
  - Lifecycle: `hashmap__init()`, `hashmap__new()`, `hashmap__clear()`, `hashmap__free()`.
  - Capacity growth: minimum 4 buckets, doubles by `cap_bits`, grows above 75% load.
  - Core ops: `hashmap_insert()`, `hashmap_find()`, `hashmap_delete()`.
  - Internal chaining helpers: `hashmap_add_entry()`, `hashmap_del_entry()`, `hashmap_find_entry()`.
- Dependencies: `hashmap.h`, standard allocation, Linux error-pointer helpers.
- Integration role: foundational container reused by expr, fncache, evsel per-package masks, and likely many other perf utilities.
- Risks:
  - No shrinking and no synchronization.
  - Ownership is caller-defined; `hashmap__clear()` frees entry nodes only, not pointed-to keys/values.
  - `hashmap_insert()` computes hash before growth using old `cap_bits`, but recomputes after growth correctly.
- Study notes:
  - Keep container semantics separate from ownership semantics; callers often free old keys/values around `hashmap__set()`.

## `sources/bpf-next/tools/perf/util/hashmap.h`
- Purpose: public hashmap API, type-polymorphic casting macros, hashing helpers, and iteration macros.
- Important symbols/config:
  - `hash_bits()` uses multiplicative hashing; `str_hash()` is the shared string hash.
  - `hashmap_hash_fn` / `hashmap_equal_fn` operate on `long`-sized keys.
  - `struct hashmap_entry` exposes both integer and pointer views through unions.
  - Insert-strategy enum: `ADD`, `SET`, `UPDATE`, `APPEND`.
  - Safety macro `hashmap_cast_ptr()` enforces that out-parameters point to `long`-sized slots.
  - Iteration macros cover whole-map and per-key traversal, including safe removal forms.
- Dependencies: standard headers only.
- Integration role: the generic API layer that lets perf code use the same implementation for strings, pointers, integers, and multimaps.
- Risks:
  - Macro-heavy interface depends on C type sizes and can be opaque in debugger output.
  - Caller misuse of ownership or type assumptions can compile cleanly yet mis-handle memory.
- Study notes:
  - Understanding the `long`/pointer punning model is essential before modifying callers.
  - `HASHMAP_APPEND` effectively turns the container into a multimap; iteration macros matter for correctness.
