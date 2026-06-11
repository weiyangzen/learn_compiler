## `sources/bpftrace/src/bpftrace.cpp`
- Purpose: main runtime orchestration for a `BPFtrace` session. It filters probes, loads bytecode, prepares unwind/BTF/output state, attaches probes in deterministic order, runs begin/test/bench/end probes, polls ring/perf buffers, prints maps, and handles finalization.
- Important symbols/configuration: global debug/quiet/verbose/dry-run flags; `log_probe_attach_failure()`, `set_rlimit_nofile()`, `attach_reverse()`; `PerfEventContext` plus `event_printer()` dispatching `async_action::AsyncHandlers`; `run()` as the central execution path; `poll_output()` for ringbuf/perf-buffer drain logic; `get_buffer_pages()` deriving buffer sizing from `config_->perf_rb_pages` or available memory.
- Dependencies/integration: heavily tied to `BpfBytecode`, `AttachedProbe`, `BTF`, `BPFfeature`, `Config`, `output::*`, async actions, libbpf/bcc APIs, child/process monitors, DWARF unwind loaders, and symbol resolvers. It is the glue between AST-derived probe resources and the live kernel/user-space tracing session.
- Risks: many runtime branches depend on kernel/libbpf behavior; attach failure policy is config-driven; test/benchmark execution uses `bpf_prog_test_run_opts` with kernel-version quirks; output polling stops on signals/child death/finalize and can silently skip remaining events if state flips; symbol/path helpers read `/proc`, `/etc/passwd`, `/proc/kallsyms`; regex probe filters disable autoload on filtered programs.
- Study notes: attachment ordering matters because kernel probe firing order is inconsistent; iter probes are exclusive and handled via `bpf_iter_create`; DWARF unwind data must currently be parsed before program load because maps are resized up front; event loss is tracked both incrementally and at shutdown.

## `sources/bpftrace/src/bpftrace.h`
- Purpose: declares the top-level `BPFtrace` state object and public runtime API used by parsing/codegen/execution phases.
- Important symbols/configuration: globals `bt_debug`, `bt_quiet`, `bt_verbose`, `dry_run`; `DebugStage`; `BPFtrace` members for resources, bytecode, BTF/features, config, symbols, child/proc monitors, attached probes, pcap writers, buffer state, and signal flags.
- Dependencies/integration: inherits `ast::State<"bpftrace">`; depends on AST passes, bytecode/program abstractions, BTF, symbol managers, output, probe matcher, proc helpers, and result/error utilities. This header defines the shared state surface passed throughout the compiler/runtime pipeline.
- Risks: large mutable state surface means many subsystems couple through `BPFtrace`; lifetime-sensitive members include ring/perf buffers, child processes, and cached DWARF objects.
- Study notes: `pid()` only reflects `procmon_`, not `child_`; `get_buffer_pages()` semantics are documented inline; several methods are virtual specifically for testability/mocking (`add_probe`, `attach_probe`, `resolve_uname`, `resume_tracee`, `get_pidns_self_stat`).

## `sources/bpftrace/src/btf.cpp`
- Purpose: implements the high-level BTF subsystem that loads kernel/module BTF, resolves types/fields/function signatures, dumps C definitions, and exposes AST pass support.
- Important symbols/configuration: `BTF::load_vmlinux_btf()`, `load_module_btfs()`, `c_def()`, `type_of()`, `get_stype()`, `resolve_args()`, `resolve_raw_tracepoint_args()`, `get_all_traceable_funcs()`, `get_kprobes_params()`, `resolve_fields()`, `CreateParseBTFPass()`.
- Dependencies/integration: wraps libbpf BTF APIs, uses `BPFtrace::structs` to materialize `SizedType`/record layouts, integrates with `ProbeMatcher` to determine relevant modules, and populates `enum_defs_` for later symbolication/formatting.
- Risks: behavior depends on kernel BTF availability and module BTF support; anonymous type naming is synthetic and object-name dependent; `c_def()` intentionally avoids multi-module conflict resolution; there is a suspicious `" unsigned"` normalization branch that rewrites via `" long"` logic and merits inspection.
- Study notes: raw tracepoint resolution uses multiple kernel-specific prefixes; char arrays are auto-promoted to strings for user ergonomics; function argument sizing is tied to `arch::Host::arguments()` and fentry argument packing assumptions.

## `sources/bpftrace/src/btf.h`
- Purpose: declares the public BTF service used by the rest of bpftrace for type lookup, argument resolution, module loading, and BTF-derived metadata queries.
- Important symbols/configuration: `RT_BTF_PREFIXES`, `BTF_ANON_STRUCT_PREFIX`, `FuncParamLists`, `BTF::BTFObj`, `BTF::BTFId`, `enum_defs_`, state machine (`INIT`, `ERROR`, `VMLINUX_LOADED`, `VMLINUX_AND_MODULES_LOADED`).
- Dependencies/integration: exposes only the higher-level API, while hiding libbpf iteration/search details. `CreateParseBTFPass()` makes BTF loading part of the AST pass manager.
- Risks: `has_data()` performs lazy loading as a side effect; public APIs can yield partial capability depending on whether only vmlinux or also modules are loaded.
- Study notes: this header defines two parallel type systems in the repo: this high-level `BTF` that maps into legacy `SizedType`, and the separate `bpftrace::btf::Types` library under `src/btf/`.

## `sources/bpftrace/src/btf/CMakeLists.txt`
- Purpose: builds the lower-level `btf` static library from `btf.cpp`, `compat.cpp`, `helpers.cpp`, and `irbuilder.cpp`.
- Important symbols/configuration: `add_library(btf STATIC ...)`, dependency on `util`.
- Dependencies/integration: packages the standalone BTF type-system helpers separately from the higher-level runtime `BTF` class in `src/btf.cpp`.
- Risks: no explicit libbpf/LLVM linkage shown here, so those likely arrive transitively from parent targets.
- Study notes: this library is the internal BTF manipulation layer, not the runtime kernel-BTF loader.

## `sources/bpftrace/src/btf/btf.cpp`
- Purpose: implements a standalone BTF type-system abstraction over libbpf, including parsing serialized BTF, constructing new types, inspecting fields, relocating/appending/distilling type graphs, and pretty-printing.
- Important symbols/configuration: `detail::Handle` lifetime wrapper; error types `ParseError`, `TypeError`, `UnknownType`, `KindMismatch`; `BaseType::size/alignment`; type builders like `Integer::add`, `Struct::add`, `Union::add`, `FunctionProto::add`; `Types::parse/distill/relocate/append/emit_decl`.
- Dependencies/integration: relies on libbpf BTF builders/introspection, `util::TempFile` for parse-from-bytes, and `helpers::getMapInfo()` for custom `Struct` formatting. It is a generic type library reused by compat/IR-building helpers.
- Risks: parse path writes bytes to temp files rather than parsing from memory directly; some builder calls ignore individual libbpf return codes inside loops; unions are size-only in some conversions; unsupported types often degrade to error or weak placeholder handling.
- Study notes: `Handle` keeps split-BTF base objects alive via `base_`; `Struct::add` computes layout from alignment/size, but cannot encode bitfields; pretty-printing treats specially shaped anonymous structs as encoded map descriptors.

## `sources/bpftrace/src/btf/btf.h`
- Purpose: declares the standalone BTF type model and variant-based API for representing and manipulating BTF kinds.
- Important symbols/configuration: `detail::Handle`; error classes; `BaseType`; `Type<T,Kind>` CRTP; concrete wrappers (`Integer`, `Pointer`, `Struct`, `Function`, `Var`, etc.); `VariantType`; `FieldInfo`; `Types` container/iterator.
- Dependencies/integration: this API isolates libbpf `struct btf*` details behind typed wrappers and result-based lookup/build methods; higher-level helpers convert these into bpftrace-native `SizedType` or LLVM IR.
- Risks: `VariantType::lookup(handle, type_id)` asserts the BTF entry exists; forward declarations and float support are intentionally limited.
- Study notes: `ValueType` excludes non-value BTF entities; `AnyType` includes all kinds. `Types` can be constructed empty, cloned as split BTF, or based on an existing raw `struct btf *`.

## `sources/bpftrace/src/btf/compat.cpp`
- Purpose: converts the standalone `bpftrace::btf` type wrappers into legacy bpftrace `SizedType` values.
- Important symbols/configuration: `CompatTypeError`; overload set `getCompatType(...)`; `CompatTypeCache` cycle breaker; `asRecord()` for struct/union conversion.
- Dependencies/integration: bridges the new BTF type system to the older `types.h`/`struct.h` representation used elsewhere in bpftrace.
- Risks: lossy conversions are common: functions/data sections/vars become `void*`, floats become raw buffers, bitfield metadata is dropped, and unions/structs share one offset-based record conversion path.
- Study notes: type tags `"user"`, `"percpu"`, `"rcu"` get special treatment; int8 arrays become strings, matching higher-level BTF behavior.

## `sources/bpftrace/src/btf/compat.h`
- Purpose: declares the compatibility layer from `bpftrace::btf` types to `SizedType`.
- Important symbols/configuration: `CompatTypeError`, `CompatTypeCache`, `compatTypeFor<>`, overload declarations for each supported BTF wrapper.
- Dependencies/integration: purely an adapter header used where legacy code needs types extracted from the standalone BTF library.
- Risks: template dispatch falls back to overload availability; unsupported types surface runtime errors rather than compile-time exclusion.
- Study notes: the zero-arg `getCompatType(type)` helper always starts with a fresh cache, so recursive reuse only happens within one conversion tree.

## `sources/bpftrace/src/btf/helpers.cpp`
- Purpose: provides convenience helpers to encode tuples and synthetic map descriptions into the standalone BTF type system, and to decode those map descriptions back.
- Important symbols/configuration: `MapError`, `createTuple()`, `createMap()`, `getMapInfo()`, `MapInfo`.
- Dependencies/integration: used to represent map metadata as a struct with four fields (`type`, `max_entries`, `key`, `value`) encoded via pointer-to-array/pointer-to-type tricks.
- Risks: map recognition is shape-based and strict about field order/names; special integer helper types `"int"` and `"__ARRAY_SIZE_TYPE__"` are synthesized if missing.
- Study notes: this is not kernel BTF map metadata; it is an internal encoding convention for bpftrace’s BTF utility layer.

## `sources/bpftrace/src/btf/helpers.h`
- Purpose: declares tuple/map helper utilities for the standalone BTF library.
- Important symbols/configuration: `MapError`, `MapInfo`, `createTuple()`, `createMap()`, `getMapInfo()`.
- Dependencies/integration: shared by `btf/btf.cpp` pretty-printing and any code that wants structured map type encoding.
- Risks: none beyond the encoding convention’s fragility.
- Study notes: `MapInfo.key` and `.value` use `AnyType`, so callers can preserve richer BTF types than the legacy compatibility layer.

## `sources/bpftrace/src/btf/irbuilder.cpp`
- Purpose: converts standalone BTF types into LLVM IR types.
- Important symbols/configuration: `intType()`, overloads `getType(...)` for integers, pointers, arrays, structs, unions, enums, typedef/qualifiers, and function prototypes.
- Dependencies/integration: bridges the `bpftrace::btf` library to LLVM IR construction, likely for codegen or tests around synthetic BTF-based type reconstruction.
- Risks: unions are lowered to packed single-field byte arrays; pointer address spaces are ignored and become generic `ptr`; struct packing is inferred from monotonically increasing bit offsets and may not faithfully represent all layouts/bitfields.
- Study notes: variadic functions are detected by a trailing `void` parameter in `FunctionProto`.

## `sources/bpftrace/src/btf/irbuilder.h`
- Purpose: declares BTF-to-LLVM-IR conversion helpers and default template dispatch.
- Important symbols/configuration: `defaultIRTypeFor<>`, overload declarations for `getType(...)`.
- Dependencies/integration: lightweight adapter between the standalone BTF wrappers and LLVM’s `IRBuilderBase`.
- Risks: unsupported types default to `void`, which is safe for fallback but lossy.
- Study notes: variant overload uses `std::visit`, mirroring the compatibility layer design.

## `sources/bpftrace/src/build_info.cpp`
- Purpose: emits a human-readable build capability report.
- Important symbols/configuration: `BuildInfo::report()`, compile-time feature flags `HAVE_BFD_DISASM`, `HAVE_LIBDW`, `HAVE_LIBSYSTEMD`, `HAVE_BLAZESYM`, `HAVE_DW_UNWIND`, plus LLVM version macros and `BPFTRACE_VERSION`.
- Dependencies/integration: purely compile-time introspection; likely used by CLI `--info`/diagnostics.
- Risks: report only reflects build-time features, not runtime availability of kernel/BTF/libbpf capabilities.
- Study notes: output is stable and line-oriented, useful for support/debug logs.

## `sources/bpftrace/src/build_info.h`
- Purpose: declares the `BuildInfo` report helper.
- Important symbols/configuration: `BuildInfo::report()`.
- Dependencies/integration: minimal public surface.
- Risks: none.
- Study notes: intentionally static-only utility.

## `sources/bpftrace/src/config.cpp`
- Purpose: implements configuration parsing, validation, env loading, rename/deprecation handling, and default user-symbol-cache policy.
- Important symbols/configuration: specialized `ConfigParser<>` for `uint64_t`, `bool`, `std::string`, `UserSymbolCacheType`, `ConfigMissingProbes`, `CompatibleBPFLicense`, `ConfigUnstable`; parser registry `CONFIG_KEY_MAP`; rename map `RENAMED`; env-only keys `ENV_ONLY`; `Config::set()`, `load_environment()`, `is_unstable()`.
- Dependencies/integration: depends on `types.h` enums, utility parsers/string helpers, and `config_parser.h` error types. This file defines how CLI/config/environment values reach the runtime `Config`.
- Risks: environment variable normalization is case-insensitive only after forced uppercasing; defaults depend on ASLR state via `/proc/sys/kernel/randomize_va_space`; deprecated configs are listed in header but not enforced here except renamed/env-only handling.
- Study notes: license parsing is strict string matching; `cache_user_symbols=1` means “leave default,” not a concrete mode.

## `sources/bpftrace/src/config.h`
- Purpose: declares the configuration model and related enums/errors.
- Important symbols/configuration: `ConfigMissingProbes`, `ConfigUnstable`, `CompatibleBPFLicense`; unstable option name constants; `DEPRECATED_CONFIGS`; all config fields and defaults.
- Dependencies/integration: the `Config` instance is embedded in `BPFtrace` and referenced widely at runtime and during codegen/loading.
- Risks: many defaults are feature-macro-dependent (`use_blazesym`, `show_debug_info`); mutable public fields mean callers can bypass validation if they write directly.
- Study notes: `perf_rb_pages=0` means auto-sizing; missing-probe policy defaults to hard error.

## `sources/bpftrace/src/config_parser.h`
- Purpose: provides the generic config-parser extension point and the shared `ParseError`.
- Important symbols/configuration: forward template `ConfigParser<T>` and `ParseError`.
- Dependencies/integration: `config.cpp` specializes `ConfigParser` for each supported field type.
- Risks: unsupported config field types will fail at compile time until specialized.
- Study notes: this is a small customization seam rather than a full parser framework.

## `sources/bpftrace/src/cxxdemangler/CMakeLists.txt`
- Purpose: builds two alternative C++ demangler backends.
- Important symbols/configuration: `cxxdemangler_stdlib` and `cxxdemangler_llvm` static libraries.
- Dependencies/integration: selection likely happens in higher-level build logic, not shown here.
- Risks: dual-backend setup can create inconsistent demangling behavior across builds.
- Study notes: source split isolates ABI/libstdc++ dependency from LLVM dependency.

## `sources/bpftrace/src/cxxdemangler/cxxdemangler.h`
- Purpose: declares the C++ symbol demangling function.
- Important symbols/configuration: `char *cxxdemangle(const char *mangled)`.
- Dependencies/integration: caller owns the returned buffer and must `free()` it.
- Risks: ownership contract is manual and easy to misuse.
- Study notes: both backends preserve the same signature.

## `sources/bpftrace/src/cxxdemangler/cxxdemangler_llvm.cpp`
- Purpose: LLVM-based demangler backend.
- Important symbols/configuration: `llvm::itaniumDemangle`.
- Dependencies/integration: requires LLVM demangle support.
- Risks: only handles Itanium ABI names; backend choice may differ from stdlib behavior on edge cases.
- Study notes: function directly returns LLVM-allocated heap memory compatible with `free()`.

## `sources/bpftrace/src/cxxdemangler/cxxdemangler_stdlib.cpp`
- Purpose: standard-library/ABI demangler backend.
- Important symbols/configuration: `abi::__cxa_demangle`.
- Dependencies/integration: depends on `<cxxabi.h>` and toolchain runtime.
- Risks: platform/toolchain-specific availability and behavior.
- Study notes: same ownership model as the LLVM backend.

## `sources/bpftrace/src/debugfs/CMakeLists.txt`
- Purpose: builds the `debugfs` helper library.
- Important symbols/configuration: single-source static library `debugfs`.
- Dependencies/integration: trivial packaging for path helpers.
- Risks: none in build snippet.
- Study notes: no extra link dependencies declared.

## `sources/bpftrace/src/debugfs/debugfs.cpp`
- Purpose: defines canonical debugfs path helpers.
- Important symbols/configuration: `DEBUGFS` macro, `path()`, `path(file)`.
- Dependencies/integration: used by callers that need stable access to kernel debugfs locations.
- Risks: hardcodes `/sys/kernel/debug`; no mount/namespace detection.
- Study notes: intentionally tiny wrapper, not a probing utility.

## `sources/bpftrace/src/debugfs/debugfs.h`
- Purpose: declares debugfs path helpers and a specialized kprobes blacklist path.
- Important symbols/configuration: `path()`, `path(file)`, `kprobes_blacklist()`.
- Dependencies/integration: convenience API for probe validation or diagnostics elsewhere.
- Risks: assumes standard debugfs layout.
- Study notes: inline `kprobes_blacklist()` simply appends `kprobes/blacklist`.

## `sources/bpftrace/src/disasm.cpp`
- Purpose: runtime selection wrapper for instruction-alignment checking/disassembly support.
- Important symbols/configuration: `DummyDisasm`, `Disasm::Disasm`, compile-time `HAVE_BFD_DISASM`.
- Dependencies/integration: wraps either `BfdDisasm` or a no-support stub implementing `IDisasm`.
- Risks: behavior silently degrades to `NotSupp` when BFD disassembly is unavailable.
- Study notes: this file only handles backend selection, not disassembly logic itself.

## `sources/bpftrace/src/disasm.h`
- Purpose: declares the disassembly abstraction used to check alignment.
- Important symbols/configuration: `AlignState`, `IDisasm`, `Disasm`.
- Dependencies/integration: callers use `Disasm::is_aligned()` without caring which backend is compiled in.
- Risks: abstraction is narrow; only alignment queries are exposed.
- Study notes: `Disasm` is a simple owning façade over a polymorphic backend.

## `sources/bpftrace/src/dwarf/dwunwind.cpp`
- Purpose: parses ELF/DWARF unwind info, canonicalizes DWARF expressions/rules, deduplicates entries, builds compact unwind tables, and generates per-process mapping records for eBPF-side stack unwinding.
- Important symbols/configuration: constants `CFT_ENTRY_SIZE`, `CHUNK_SIZE`; expression encoders `append_u*`, `expr_get*`, `convert_expression()`; `DWARFUnwind::add_expression()`, `add_object_file()`, `add_pid()`, `add_new_file()`, `read_eh_frame()`; process-map parser `read_process_maps()`.
- Dependencies/integration: depends on LLVM object/DWARF APIs, serialized format constants from `stdlib/stack/dwunwind_defs.h`, and `dwunwind_table.cpp` for compact offset-map generation. Output is fed through a callback into BPF maps by the loader.
- Risks: implementation is format- and LLVM-version-sensitive; many DWARF opcodes/location forms are rejected; chunk sizing and serialized sizes are rigid; file identity caching falls back from build-id to path/size/mtime; deleted or inaccessible mappings abort unwind setup.
- Study notes: the code reserves object ID `0`/entry ID `0` as sentinels; unwind table generation is incremental and chunked; current implementation only supports LLVM 21+ unwind-table extraction path, otherwise returns `UnsupportedFormat`.

## `sources/bpftrace/src/dwarf/dwunwind.h`
- Purpose: declares the DWARF unwind extractor and table/mapping enums.
- Important symbols/configuration: map-name constants `DWUNWIND_*`; `DWARFError`; `TableMapping`; `TableType`; `DWARFUnwind` and its `TableFeedCallback`.
- Dependencies/integration: used by the loader to precompute and feed unwind-related BPF maps.
- Risks: API is callback-driven and stateful; caller must preserve ordering/keys expected by the implementation.
- Study notes: `add_pid()` is the public high-level entry point for process-centric unwind setup.

## `sources/bpftrace/src/dwarf/dwunwind_loader.cpp`
- Purpose: bridges `DWARFUnwind` output into `BpfBytecode` maps, with a two-phase parse-then-feed workflow.
- Important symbols/configuration: `parse_dwarf_unwind()`, `feed_dwarf_unwind()`.
- Dependencies/integration: used from `BPFtrace::run()` before and after bytecode loading. Phase 1 buffers unwind tables in memory and resizes target maps; phase 2 writes arrays/hash-map contents into actual BPF maps.
- Risks: strict ordering assumptions on generated keys; resize/update failures are treated as internal bugs; map names are hardwired to the `DWUNWIND_*` constants.
- Study notes: this split exists because dynamic hash-map resizing is not assumed available at load time.

## `sources/bpftrace/src/dwarf/dwunwind_loader.h`
- Purpose: declares the parse/feed DWARF unwind loader helpers.
- Important symbols/configuration: function signatures for the two-phase loader.
- Dependencies/integration: thin interface between runtime orchestration and the DWARF extractor.
- Risks: none beyond the underlying loader logic.
- Study notes: both helpers operate on already-created `BpfBytecode` objects.

## `sources/bpftrace/src/dwarf/dwunwind_table.cpp`
- Purpose: encodes unwind offset mappings into a compact binary-tree table optimized for lower-bound style lookup in eBPF.
- Important symbols/configuration: key/value/pointer encoders `enc_rel_key`, `enc_rel_ptr`, `enc_rel_leaf_ptr`, `enc_value`; recursive builder `build_recurse()`; public `dwunwind_build_table()`.
- Dependencies/integration: consumed by `DWARFUnwind::read_eh_frame()` to compress file-offset to unwind-entry mappings into bounded chunks.
- Risks: custom binary encoding is dense and nontrivial; max encodable table size/offset/value ranges are hardcoded; correctness relies on tree-shape invariants and reverse-order assembly.
- Study notes: tables are built back-to-front to compute forward pointers, then reversed at the end; there are three leaf formats, including an “unmarked” rightmost leaf optimization.

## `sources/bpftrace/src/dwarf/dwunwind_table.h`
- Purpose: declares the compact unwind-table builder.
- Important symbols/configuration: `dwunwind_build_table(...)`.
- Dependencies/integration: isolated helper used only by the DWARF unwind extractor.
- Risks: API exposes raw byte-vector generation with no schema wrapper.
- Study notes: comments document the on-wire format and are essential for understanding the eBPF-side consumer.
