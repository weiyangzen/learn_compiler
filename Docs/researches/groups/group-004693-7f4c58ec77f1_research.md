## `sources/bpftrace/src/dwarf_parser.cpp`
- Purpose: libdw/libdwfl-backed DWARF adapter for type lookup, function signature extraction, CU/source matching, and source line to instruction address mapping.
- Important symbols: `Dwarf::GetFromBinary()` opens an offline DWFL session and rejects binaries with missing `debugaltlink`; `next_cu_info()` transparently upgrades skeleton CUs to split CUs when possible; `get_stype()` converts DWARF DIEs into `SizedType`; `resolve_fields()` populates `bpftrace_->structs`; `line_to_addr()` walks DWARF line tables.
- Dependencies: `elfutils` (`libdw`, `libdwfl`, `libdwelf`), `BPFtrace`, `Struct`/`SizedType`, `util::path_ends_with`, logging. Entire implementation is gated by `HAVE_LIBDW`.
- Integration role: bridges external debug info into bpftrace’s internal type system and argument-layout model, enabling typed function args, struct field resolution, and file:line probes.
- Risks: many DWARF helpers are assumed to succeed after attribute presence checks; malformed/missing DWARF is partly defended against (`get_die_name`, early `debugaltlink` check) but not uniformly. `find_type()` only searches `DW_TAG_structure_type`, so unions/enums/typedef-only lookups by name are not covered here.
- Study notes: array handling special-cases char arrays into strings; bitfield offset math differs for DWARF >=4 vs older encodings; split-DWARF warning path intentionally degrades instead of failing because skeleton CUs still carry minimal line/range info.

## `sources/bpftrace/src/dwarf_parser.h`
- Purpose: public DWARF parsing interface plus `DwarfParseError`; also defines a stub `Dwarf` API when libdw is unavailable.
- Important symbols: `Dwarf::GetFromBinary()`, `get_function_params()`, `resolve_args()`, `get_stype()`, `resolve_fields()`, `line_to_addr()`. `CuInfo` abstracts regular vs split CU DIE ownership/lifetime.
- Dependencies: `struct.h`, `types.h`, `util/result.h`, `std::filesystem`, and `elfutils/libdwfl.h` under `HAVE_LIBDW`.
- Integration role: presents a small, optional debug-info service boundary to the rest of bpftrace while hiding libdw session management and split-DWARF details.
- Risks: the no-libdw stub returns empty/default errors silently enough that callers must check for `nullptr`/failed `Result`; `debuginfo_path_cstr_` lifetime comment is important because DWFL dereferences lazily.
- Study notes: the header documents the subtle ownership rule for split CU DIEs and why `debuginfo_path_` must stay alive for the full DWFL session.

## `sources/bpftrace/src/format_string.cpp`
- Purpose: parses bpftrace format strings, validates argument types against specifiers, and renders runtime `Primitive` values.
- Important symbols: `FormatSpec::regex` recognizes libc-style specifiers plus bpftrace extensions `r`, `rx`, `rh`, `gr`; `FormatString::parse()` splits literal fragments from specs; `check()` enforces arity/basic type compatibility; `FormatSpec::apply()` dispatches to conversion helpers.
- Dependencies: `output::Primitive`, `SizedType`/`Type`, `util::hex_format_buffer`, `util::GFPFlags`, `util/result`.
- Integration role: shared formatting engine for `printf`-style builtins and output paths that need stable specifier semantics independent of libc `printf`.
- Risks: `space_prefix` is parsed but never applied during formatting; width/precision `*` is recognized syntactically but not implemented semantically; unsupported specifiers fall back to string conversion at apply-time but are rejected earlier by `check()`.
- Study notes: symbolic values are coerced through their numeric payload for numeric/GFP formatting; runtime formatting embeds conversion failures inline as `!{error}` instead of aborting output.

## `sources/bpftrace/src/format_string.h`
- Purpose: declares parsed-format data model (`FormatSpec`, `FormatString`) and `FormatError`.
- Important symbols: public `fragments` and `specs` allow external manual validation; `serialize()` reparses on deserialization if caches are empty.
- Dependencies: `<regex>`, `<tuple>`, `types.h`, cereal friendship.
- Integration role: lightweight reusable formatting object that can be stored, serialized, and reused after AST/codegen phases.
- Risks: `FormatError` exposes only logging, not an accessor for the message; callers rely on `ErrorInfo` rendering.
- Study notes: API separates static validation (`check`) from runtime value formatting (`format`), which matters because some runtime `Primitive` variants cannot be fully type-checked statically.

## `sources/bpftrace/src/functions.cpp`
- Purpose: function registry implementation for builtin, script, and external callable functions.
- Important symbols: `FunctionRegistry::add()` rejects duplicate non-builtin definitions per fully qualified name; `can_implicit_cast()` defines relaxed compatibility rules; `get()` resolves by `(namespace,name)` and emits AST diagnostics on failure.
- Dependencies: `SizedType::FitsInto()`, string/pointer predicates on `SizedType`, AST diagnostics via `ast::Node`.
- Integration role: central callable-symbol table used during semantic analysis to resolve script calls and imported/external functions.
- Risks: no true overload set beyond builtin-vs-nonbuiltin shadowing; `get()` assumes at most two candidates and only validates the preferred one, so richer overloads are intentionally unsupported.
- Study notes: strings can implicitly cast to `char*`-like pointers and to other string types; non-builtin definitions shadow builtins of the same fq-name.

## `sources/bpftrace/src/functions.h`
- Purpose: declares function metadata classes `Param`, `Function`, and `FunctionRegistry`.
- Important symbols: `Function::Origin` distinguishes builtin/script/external; `FunctionRegistry::FqName` plus `HashFqName` key functions by optional namespace.
- Dependencies: AST headers for diagnostics, `types.h`, `util/hash.h`.
- Integration role: type-level representation of callable APIs; storage keeps owning `unique_ptr<Function>` plus reference-wrapper index for lookup stability.
- Risks: registry is name-based only, so signatures do not participate in uniqueness beyond the builtin exception policy.
- Study notes: `FqName::str()` exists but is unused in the visible implementation; likely useful for diagnostics elsewhere.

## `sources/bpftrace/src/globalvars.cpp`
- Purpose: manages BPF global-variable metadata, CLI named-parameter parsing, BTF-based section offset discovery, and map initial-value patching.
- Important symbols: `find_btf_var_offsets()` maps variable names to offsets inside BTF-described data sections; `update_global_vars_rodata()` writes initial values into `.rodata`; `update_global_vars_custom_rw_section()` resizes per-CPU-style RW sections; `GlobalVars::get_named_param_vals()` parses and type-checks `--param[=value]`.
- Dependencies: libbpf/btf APIs, `RequiredResources`, `Config`, `util::to_int/to_uint`, boolean-string helpers, `FatalUserException`, logging.
- Integration role: connects compile-time generated BPF globals with runtime configuration and resource sizing before program load.
- Risks: string writes use `strncpy(var, val.c_str(), val.size() + 1)` with no local bounds check, so safety depends on earlier sizing/validation not shown here; RW section logic assumes exactly one variable per custom section and offset zero.
- Study notes: some globals are resource-sized buffers whose `SizedType` depends on `RequiredResources`; `NUM_CPUS`, `MAX_CPU_ID`, and `CHILD_PID` are injected automatically at update time.

## `sources/bpftrace/src/globalvars.h`
- Purpose: declares global-variable constants, config tables, named-parameter error types, and `GlobalVars`.
- Important symbols: `GLOBAL_VAR_CONFIGS` is the visible source of truth for known globals and their backing ELF section names; `GlobalVarValue` is a `variant<string,int64_t,uint64_t,bool>`; `UnknownParamError::hint()` renders help-oriented expected-option text.
- Dependencies: libbpf headers, `types.h`, `util/result.h`, cereal serialization hooks.
- Integration role: schema layer for runtime globals shared across codegen/resource analysis/load phases.
- Risks: `GLOBAL_VAR_CONFIGS` is a namespace-scope object in a header, so each TU gets its own internal copy; acceptable here but worth noting for size/init cost. `get_type()` is declared but not defined in the visible subset.
- Study notes: buffer globals intentionally omit `type` in the config table because their element layout is derived dynamically from resources/config rather than a scalar enum.

## `sources/bpftrace/src/ksyms.cpp`
- Purpose: kernel symbol resolution backend with BCC fallback and optional BlazeSym support.
- Important symbols: `resolve_bcc()` uses `bcc_symcache`; `resolve_blazesym_impl()` symbolicates kernel addresses, optionally with inline frames and source info; `resolve()` switches backend based on `config_.use_blazesym`.
- Dependencies: `bcc_syms`, optional `blazesym`, `Config`, `SCOPE_EXIT`.
- Integration role: runtime stack/address pretty-printer for kernel symbols in textual/perf-style outputs.
- Risks: BlazeSym symbolizer is created once using `config_.show_debug_info`, while `resolve_blazesym_impl()` also accepts `show_debug_info`; per-call changes cannot fully override creation-time settings. Source-file formatting assumes `dir/file` concatenation is valid when both exist.
- Study notes: perf mode suppresses `@file:line` and prints inline frames differently; unresolved addresses fall back to pointer-string formatting.

## `sources/bpftrace/src/ksyms.h`
- Purpose: declares the `Ksyms` resolver façade.
- Important symbols: single public API `resolve(addr, show_offset, perf_mode, show_debug_info)`.
- Dependencies: `config.h`, optional `<blazesym.h>`.
- Integration role: hides backend-specific caches/handles and compile-time feature selection from callers.
- Risks: copy is deleted but move is not declared; lifetime is effectively non-movable due to owning raw backend handles.
- Study notes: BCC cache handle is stored as `void *`, matching BCC C API opacity.

## `sources/bpftrace/src/lockdown.cpp`
- Purpose: detects Linux kernel lockdown state and emits a user-facing warning for incompatible confidentiality mode.
- Important symbols: `read_security_lockdown()` parses `/sys/kernel/security/lockdown`; `emit_warning()` prints INSTALL.md guidance.
- Dependencies: standard file I/O only; several included sys headers are unused in the visible implementation.
- Integration role: startup gate in `main.cpp` before attempting privileged BPF operations.
- Risks: parser assumes bracketed field tokens are non-empty and formatted as expected; unsupported/missing sysfs file degrades to `Unknown`.
- Study notes: only confidentiality mode is treated as fatal by the caller; integrity mode is detectable but not blocked here.

## `sources/bpftrace/src/lockdown.h`
- Purpose: small interface for lockdown detection.
- Important symbols: `LockdownState` enum and `detect()/emit_warning()`.
- Dependencies: `<iostream>`.
- Integration role: isolates kernel-lockdown probing so CLI/startup code can stay policy-focused.
- Risks: none beyond the coarse `Unknown` fallback encoded in the API.
- Study notes: header documents that `Unknown` means detection failure, not necessarily unlocked.

## `sources/bpftrace/src/log.cpp`
- Purpose: implements centralized logging sink plus RAII log streams.
- Important symbols: `Log::take_input()` formats severity, optional source location/context, and ANSI colors; `LogStream::~LogStream()` flushes accumulated text on scope exit; `LogStreamBug::~LogStreamBug()` always logs and aborts.
- Dependencies: `log.h`, `std::optional`, stream formatting.
- Integration role: shared diagnostics path for warnings/errors/debug output across CLI, runtime, and internal bug checks.
- Risks: `enabled_map_[type]` uses `operator[]`, so querying an unknown `LogType` would insert defaults, though current enum coverage is complete. `BUG` logging is process-terminating by destructor side effect.
- Study notes: debug logs get `[file:line]` prefixes automatically; trailing newline trimming in `take_input()` avoids double-spacing.

## `sources/bpftrace/src/log.h`
- Purpose: declares logging enums, sink, RAII stream types, ANSI colors, and convenience macros.
- Important symbols: `LOG(type, ...)`, `DISABLE_LOG`, `ENABLE_LOG`; `LogStreamBug` forces `LogType::BUG`.
- Dependencies: standard stream/optional containers.
- Integration role: macro front-end used widely for source-location-preserving diagnostics.
- Risks: `disable()` asserts that `BUG`/`ERROR` cannot be disabled; in release builds that assert may disappear, so misuse could still mutate state if called directly.
- Study notes: macro variants support plain stderr logging, alternate output streams, and source-location/source-context-enriched messages.

## `sources/bpftrace/src/main.cpp`
- Purpose: CLI entrypoint covering argument parsing, environment-sensitive setup, AST/pass pipeline assembly, formatting/listing/info modes, codegen, and runtime execution.
- Important symbols/config: `Args` aggregates CLI state; `parse_args()` handles modes/options including `--mode`, `--debuginfo`, `--aot`, `--traceable-functions`; `CreateDynamicPasses()`/`CreateAotPasses()` define pass subsets; `extra_flags()` discovers kernel header flags plus user include directives.
- Dependencies: libbpf, many AST passes, `BPFtrace`, `ProbeMatcher`, symbol info providers, lockdown detection, temp-file helper, output buffering enum, environment/config helpers.
- Integration role: orchestration layer joining frontend parse/semantic passes, backend codegen/linking, and runtime loader/runner.
- Risks: `enforce_infinite_rlimit_memlock()` logs `std::strerror(err)` where `err` is `setrlimit`’s return code, not `errno`; warning text can therefore be misleading. `parse_args()` exits directly from many branches, so it is not library-friendly. Colorization auto-detection requires both stdout and stderr to be TTYs.
- Study notes: listing without a program bypasses AST creation; format mode parses only and writes atomically via temp file + rename; debug stages can inject AST/IR/ASM dumps into the pass manager.

## `sources/bpftrace/src/map_info.h`
- Purpose: serializable metadata structs describing map schemas and special aggregate parameters.
- Important symbols: `HistogramArgs`, `LinearHistogramArgs`, `TSeriesArgs`, and `MapInfo` with `detail` as a discriminated variant.
- Dependencies: libbpf `bpf_map_type`, `SizedType`, `TSeriesAggFunc`, cereal serialization.
- Integration role: compact compile/runtime handoff structure for map declaration semantics, backing map type, and aggregate-specific parameters.
- Risks: equality operators are non-`const`, which limits use with const instances/algorithms. Defaults like `-1` encode “unset” semantically and require careful downstream handling.
- Study notes: `is_scalar` is orthogonal to `key_type/value_type` and likely controls printing/storage behavior rather than raw BPF layout.

## `sources/bpftrace/src/output/CMakeLists.txt`
- Purpose: builds the `output` static library from `json.cpp`, `output.cpp`, and `text.cpp`.
- Important configuration: `target_link_libraries(output util)` makes output formatting depend on shared utility code.
- Dependencies: CMake build system and the `util` target.
- Integration role: isolates output backends into a dedicated library that other bpftrace components can link.
- Risks: header-only helpers like `capture.h`/`discard.h` are not explicit sources, so changes there rely on dependents recompiling correctly.
- Study notes: only concrete emitter implementations are compiled here; interfaces/wrappers live in headers.

## `sources/bpftrace/src/output/buffer_mode.h`
- Purpose: shared enum for stdout buffering policy.
- Important symbols: `OutputBufferConfig::{UNSET,LINE,FULL,NONE}`.
- Dependencies: none.
- Integration role: decouples CLI option parsing from runtime/output implementation details.
- Risks: none visible; semantics are applied in `main.cpp` via `setvbuf`.
- Study notes: comment explicitly frames it as a lightweight cross-module enum.

## `sources/bpftrace/src/output/capture.h`
- Purpose: output decorator that forwards all events while counting errors, lost events, and attached probes.
- Important symbols: `CaptureOutput`, counters `error_count`, `lost_events_count`, `attached_probes_count`.
- Dependencies: `output/output.h`.
- Integration role: useful for tests/bench harnesses or higher-level orchestration that needs side-channel statistics without changing emitted output.
- Risks: not thread-safe; counters increment on forwarded calls only, so bypassing this wrapper elsewhere would miss events.
- Study notes: `printf()` treats `PrintfSeverity::ERROR` specially, and `runtime_error()` also increments `error_count`.

## `sources/bpftrace/src/output/discard.h`
- Purpose: null-object `Output` implementation that drops all events.
- Important symbols: `DiscardOutput` overrides every virtual method with no-ops.
- Dependencies: `output/output.h`.
- Integration role: sink for tests, benchmarks, or silent execution paths where output generation should be suppressed without conditional branches at call sites.
- Risks: total loss of diagnostics if used accidentally; no counters or tracing.
- Study notes: all parameters are explicitly marked `[[maybe_unused]]`, keeping warning-free header-only implementation.

## `sources/bpftrace/src/output/json.cpp`
- Purpose: JSON output backend plus a template-based JSON emitter framework for `Primitive`, `Value`, and special message envelopes.
- Important symbols: `JsonEmitter<>` specializations; `emit_data()` standardizes `{"type","data"}` messages; `JsonOutput::map()` classifies hist/stats/tseries; `runtime_error()` and `printf()` emit structured diagnostic events.
- Dependencies: `output/json.h`, `Primitive`/`Value` model, `RuntimeErrorInfo`, `strerror`.
- Integration role: machine-readable runtime output format for values, maps, tests, benchmarks, warnings, and runtime errors.
- Risks: integer emission intentionally stringifies values that cannot round-trip through double, which preserves data but changes JSON type. String escaping only handles control chars through `\u` for `<= 0x1f`; higher Unicode handling relies on source bytes already being acceptable UTF-8.
- Study notes: histogram JSON intentionally uses closed intervals by subtracting one from upper labels when possible; symbolic primitives emit only numeric payloads in JSON.

## `sources/bpftrace/src/output/json.h`
- Purpose: declares `JsonOutput`.
- Important symbols: overrides every `Output` event channel, including testing and benchmarking hooks.
- Dependencies: `output/output.h`, `<iostream>`.
- Integration role: public backend interface used when CLI selects JSON output.
- Risks: output stream ownership is external; caller must keep `out_` alive.
- Study notes: constructor defaults to `std::cout`, matching text backend behavior.

## `sources/bpftrace/src/output/output.cpp`
- Purpose: defines comparison operators for composite `Primitive` members and stream insertion for `Primitive`.
- Important symbols: `operator<=>`/`operator==` for `Array`, `Tuple`, `Record`; `operator<<` delegates rendering to `TextOutput`.
- Dependencies: `output/text.h`.
- Integration role: centralizes the default textual representation of primitives so both generic streams and other subsystems share one formatter.
- Risks: `Primitive` stream formatting always depends on `TextOutput`, so textual semantics are coupled to that backend.
- Study notes: buffer comparison is defaulted in the header, but array/tuple/record comparisons are out-of-line here.

## `sources/bpftrace/src/output/output.h`
- Purpose: core output-domain model and abstract output interface.
- Important symbols: `Primitive` variant for atomic/composite/orderable values; `Value` variant for higher-level aggregations (`Histogram`, `OrderedMap`, `Stats`, `TimeSeries`); abstract `Output` virtual API.
- Dependencies: `required_resources.h` for `RuntimeErrorInfo`, chrono, variant, string/vector.
- Integration role: shared contract between runtime event producers and text/JSON/auxiliary output sinks.
- Risks: `Primitive::Variant` mixes semantic and display-oriented types (`Symbolic`, `Timestamp`, `Duration`), so backends must preserve agreed formatting behavior manually.
- Study notes: `Value::Stats` is a tagging wrapper that changes output encoding rather than underlying payload structure.

## `sources/bpftrace/src/output/text.cpp`
- Purpose: human-readable output backend plus text emitters for all `Primitive`/`Value` forms.
- Important symbols: `TextEmitter<>` specializations; `TextOutput::map()` chooses layout by value kind; histogram rendering builds ASCII bars; timeseries rendering builds an inline graph; `runtime_error()` turns helper/runtime issues into source-located warnings.
- Dependencies: libbpf helper IDs, `log.h`, `util::hex_format_buffer`, `util::duration_str`, time helpers.
- Integration role: default CLI presentation layer for live tracing, diagnostics, tests, and benchmarks.
- Risks: many outputs include ANSI color sequences unconditionally in test summaries, unlike logging which has configurable colorization. Histogram/timeseries formatting assumes terminal-style fixed-width presentation.
- Study notes: tuple keys in map output strip outer parentheses for legacy formatting; `printf(errorf/warnf)` walks macro-expansion/source chains and logs “expanded from” frames.

## `sources/bpftrace/src/output/text.h`
- Purpose: declares `TextOutput`.
- Important symbols: public `primitive()` helper for formatting a single `Primitive` without wrapping it in a `Value`.
- Dependencies: `output/output.h`, `<iostream>`.
- Integration role: default concrete `Output` backend and the formatter used indirectly by `Primitive` stream insertion.
- Risks: stream references are external and not owned; error and normal streams can diverge by caller choice.
- Study notes: constructor defaults mirror standard CLI expectations: stdout for values, stderr for warnings/errors.
