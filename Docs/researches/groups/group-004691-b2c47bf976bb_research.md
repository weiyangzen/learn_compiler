## `sources/bpftrace/src/ast/passes/types/type_map.h`
- Purpose: immutable-ish lookup wrapper for resolved AST types, exposed as pass state `"resolved-types"`.
- Important symbols: `TypeMap`, `type(Node*)`, `type(const Expression&)`, `map_key_type()`, `map_value_type()`, `find_map_*()`, and private `none_type()` fallback.
- Dependencies: built on `ResolvedTypes` from `type_resolver.h`; uses `get_map_key_name()` / `get_map_value_name()` naming convention to address map key/value pseudo-variables.
- Integration role: downstream passes can query node, map key, and map value types without handling the raw `variant`-keyed map.
- Risks: missing entries silently return `CreateNone()`; callers that do not distinguish `none` from real types may mask resolution failures.

## `sources/bpftrace/src/ast/passes/types/type_resolver.cpp`
- Purpose: core type inference engine for bpftrace AST. It collects type constraints, resolves them with a worklist solver, reruns around comptime/AST transformations, then applies casts and final type checking.
- Important symbols:
  - Local tables: `VOID_RETURNING_FUNCS`, `SIMPLE_BUILTIN_TYPES`, `SIMPLE_CALL_TYPES`, `AGGREGATE_HINTS`.
  - `find_addrspace()`: maps `ProbeType` to kernel/user/none address space.
  - `TypeResolver`: stores `ResolvedTypes`, dependency graph, worklist, and fixed-point solving logic.
  - `TypeRuleCollector`: AST visitor that emits rules and seeds known types.
  - Helper functions: `get_binop_ptr`, `get_binop_int`, `get_binop_type`, `update_cast_expr`, `is_valid_assignment`.
  - Pass entrypoint: `CreateTypeResolverPass()`.
- Dependencies: tightly coupled to AST node classes, `SizedType`, BTF/type metadata, map metadata, named params, macro registry, fold/transform/checker passes, and probe metadata (`progtype`, `ProbeType`, structs/BTF lookup).
- Integration role:
  - Converts syntax and probe context into concrete `SizedType` assignments.
  - Encodes special rules for maps, aggregates, builtins, stack helpers, pointer arithmetic, introspection (`sizeof`, `typeof`, `offsetof`, `typeinfo`), and loop context structs.
  - Bridges multi-pass typing: `fold()` -> collect/solve -> `RunAstTransformer()` -> repeat if comptime/transform changed -> `RunCastCreator()` -> re-resolve -> `RunTypeChecker()`.
- Risks:
  - Map typing is split across synthetic `name__key`/`name__val` identifiers; misuse elsewhere can desynchronize map semantics.
  - `resolve()` recursively reruns when self-initialized maps stay unresolved; bounded indirectly by outer pass loop but still subtle.
  - `TypeResolver::resolve()` tolerates some differences (`sign_flexible`, addrspace quirks, ctx access) to avoid churn; those exceptions are correctness-sensitive.
  - `find_variable_scope()` assumes prior passes eliminated shadowing; missing scope is treated as `LOG(BUG)`.
  - Many behaviors are probe- and config-dependent, especially builtins like `ctx`, `args`, `retval`, stacks, and BTF function lookup.
- Study notes:
  - The real design unit is not “node gets a type” but “type variables plus rules”. `Node*`, scoped scratch vars, and synthetic map key/value names all participate equally.
  - The outer rerun loop exists because type-driven AST rewrites and comptime folding can create new facts that require another full solve.

## `sources/bpftrace/src/ast/passes/types/type_resolver.h`
- Purpose: defines the type-variable model and pass interface used by the type resolver.
- Important symbols: `ScopedVariable`, `TypeVariable` (`Node* | ScopedVariable | std::string`), `ScopedVariableHash`, `TypeVariableHash`, `ResolvedTypes`, `get_map_value_name()`, `get_map_key_name()`, `CreateTypeResolverPass()`.
- Dependencies: depends on AST `Node`, `SizedType`, and pass-manager state plumbing.
- Integration role: this header explains how the solver can type not only AST nodes but also scoped scratch variables and separate map key/value slots.
- Risks: map key/value identity is string-based (`ident + "__key"/"__val"`), so naming convention consistency is ABI-like within the typing pipeline.

## `sources/bpftrace/src/ast/passes/types/type_system.cpp`
- Purpose: builds external type metadata from kernel/module BTF and provides a debug dump pass.
- Important symbols: `CreateTypeSystemPass()`, `CreateDumpTypesPass()`.
- Dependencies: `FunctionInfo::kernel_info().load_btf("vmlinux")`, parsed BTF from `BitcodeModules`, `TypeMetadata`, `TypeMap`, `ast::Printer`.
- Integration role:
  - `TypeSystem` aggregates all visible BTF into one `TypeMetadata::global` namespace used later by the type resolver for extern/BTF functions.
  - `DumpTypes` prints discovered BTF functions/vars and the typed AST for debugging.
- Risks: BTF parse failures from imported modules are downgraded to warnings when the failure is just `ENODATA`; other parse errors surface. Merging multiple BTF sources can fail on append.

## `sources/bpftrace/src/ast/passes/types/type_system.h`
- Purpose: declares pass state for external type metadata.
- Important symbols: `TypeMetadata : State<"type-metadata">` with `btf::Types global`, plus `CreateTypeSystemPass()` and `CreateDumpTypesPass()`.
- Dependencies: BTF type container and pass manager.
- Integration role: central shared state between BTF-loading and later type resolution.
- Risks: the comment explicitly says this is currently global, not per-probe; probe-specific typing extensions would need structural changes.

## `sources/bpftrace/src/ast/passes/unstable_feature.cpp`
- Purpose: AST pass that warns/errors when scripts use gated unstable features.
- Important symbols: `UnstableFeature` visitor, feature labels (`MAP_DECL`, `IMPORTS`, `TSERIES`, `ADDR`, `TYPEINFO`, `DW_USTACK`), helpers `get_warning()`, `get_error()`, `check_unstable_*()`, and `CreateUnstableFeaturePass()`.
- Dependencies: `BPFtrace` config flags such as `unstable_import`, `unstable_addr`, `unstable_tseries`, `unstable_typeinfo`, `unstable_dw_ustack`; `HAVE_DW_UNWIND` compile-time gate.
- Integration role: policy enforcement pass before execution; it does not rewrite AST, only emits diagnostics/log warnings.
- Risks:
  - Warnings use global logging instead of source-attached diagnostics, intentionally reducing noise but also losing precise locations.
  - `dw_ustack` has both build-time and config-time gating, so support depends on binary capabilities as well as runtime config.

## `sources/bpftrace/src/ast/passes/unstable_feature.h`
- Purpose: pass declaration header.
- Important symbols: `CreateUnstableFeaturePass()`.
- Integration role: lightweight public entrypoint for the unstable-feature checker.

## `sources/bpftrace/src/ast/passes/usdt_arguments.cpp`
- Purpose: rewrites USDT builtin argument references (`argN`) into explicit local variable assignments calling `usdt_arg(N)`, and auto-imports `stdlib/usdt` when needed.
- Important symbols: `USDTArgumentLift`, `visit(Probe&)`, `visit(Expression&)`, `var()`, `var_decl()`, `CreateUSDTImportPass()`.
- Dependencies: probe type detection (`probetype(...)=ProbeType::usdt`), AST mutation via `ASTContext::make_node`, imports subsystem (`imports.import_any`).
- Integration role:
  - Normalizes USDT argument access so later passes see ordinary variables instead of special builtins.
  - Injects the standard-library support import only if any USDT probe exists.
- Risks:
  - Rewriting uses generated names like `__usdt_arg_<n>`; collisions depend on whether earlier passes reserve/forbid them.
  - `std::stoul(builtin->ident.substr(3))` assumes `argN` format already validated elsewhere.

## `sources/bpftrace/src/ast/passes/usdt_arguments.h`
- Purpose: pass declaration header.
- Important symbols: `CreateUSDTImportPass()`.
- Integration role: public entrypoint for the USDT lifting/import pass.

## `sources/bpftrace/src/ast/signal.cpp`
- Purpose: converts signal names to numeric signal constants.
- Important symbols: static `signals` map and `signal_name_to_num()`.
- Dependencies: `<csignal>` constants via `signal_bt.h`; uses `std::ranges::for_each` to uppercase input.
- Integration role: utility for user-facing signal parsing elsewhere in the runtime/compiler stack.
- Risks: only signals present in the static table are supported; absent platform-specific signals resolve to `-1`.

## `sources/bpftrace/src/ast/signal_bt.h`
- Purpose: declares signal conversion helper without colliding with libc `<signal.h>`.
- Important symbols: `signal_name_to_num(const std::string&)`.
- Study note: filename choice is deliberate to avoid header shadowing.

## `sources/bpftrace/src/ast/visitor.h`
- Purpose: CRTP-based static visitor framework for the full AST, with generic handling for variants, vectors, optionals, and pointers.
- Important symbols: template `Visitor<Impl, R>`, per-node default `visit()` overloads, automatic dispatch helpers for `std::variant`, `std::vector`, `std::optional`, raw pointers.
- Dependencies: entire AST type graph plus `SizedType`.
- Integration role: base traversal mechanism used by many passes here (`TypeRuleCollector`, unstable-feature checker, USDT lifting).
- Risks:
  - Traversal order is encoded here and matters; `Program::visit()` comment explicitly notes ordering importance.
  - Mutation/replacement requires specialized overloads on dynamic wrapper types like `Expression`/`Statement`; otherwise visitors only traverse.

## `sources/bpftrace/src/async_action.cpp`
- Purpose: host-side handlers for async events emitted by BPF programs.
- Important symbols: helper `prepare_args()`, methods on `AsyncHandlers`: `exit`, `join`, `time`, `runtime_error`, `print_non_map`, `print_map`, `zero_map`, `clear_map`, `skboutput`, `syscall`, `cat`, `printf`.
- Dependencies: `AsyncEvent::*` layouts, `OpaqueValue`, output formatting (`format()`), runtime `BPFtrace` resources, safe mode, filesystem/system execution helpers.
- Integration role: decodes perf/ringbuf payloads into high-level output or side effects after BPF execution.
- Risks:
  - `syscall()` shells out via `sh -c`; guarded by `safe_mode_`, but still a major escape hatch.
  - `time()` ignores `max_strlen` as noted in comment.
  - Event decoding is layout-sensitive; mismatches with `async_event_types.h` or codegen would corrupt runtime behavior.

## `sources/bpftrace/src/async_action.h`
- Purpose: declares async action ID space and the runtime handler interface.
- Important symbols: `enum class AsyncAction` with reserved numeric ranges for `printf`, `syscall`, `cat`; class `AsyncHandlers`.
- Dependencies: `BPFtrace`, `output::Output`, async event type layouts.
- Integration role: numeric IDs act like a wire protocol between BPF-side codegen and userspace dispatch.
- Risks: enum ranges are ABI-sensitive; comments show reserved blocks that codegen/runtime must keep aligned.

## `sources/bpftrace/src/attached_probe.cpp`
- Purpose: implements probe attachment mechanics across kprobes, uprobes, USDT, tracepoints, perf events, iterators, raw tracepoints, and watchpoints.
- Important symbols:
  - Utility functions: `is_return_type`, `progtype`, `progtypeName`, `eventprefix`, `eventname`, `resolve_offset_*`, `check_alignment`, `open_perf_event`.
  - Error type plumbing: `AttachError::log`.
  - Concrete attachers: `AttachedKprobeProbe`, `AttachedMultiKprobeProbe`, `AttachedUprobeProbe`, `AttachedMultiUprobeProbe`, `AttachedUSDTProbe`, `AttachedTracepointProbe`, `AttachedProfileProbe`, `AttachedIntervalProbe`, `AttachedSoftwareProbe`, `AttachedHardwareProbe`, `AttachedFentryProbe`, `AttachedRawtracepointProbe`, `AttachedIterProbe`, `AttachedWatchpointProbe`.
  - Factory: `AttachedProbe::make`.
- Dependencies: libbpf/BCC attach APIs, ELF/symbol resolution, disassembler alignment checks, kernel perf APIs, CPU/thread enumeration helpers, probe metadata.
- Integration role: final runtime bridge from compiled BPF program objects to live kernel/user-space probe attachment.
- Risks:
  - Attachment behavior is highly probe-type-specific; expected attach type and offset resolution must match earlier codegen/program setup.
  - Safe mode meaningfully changes uprobe/kprobe offset validation and error handling.
  - Multi-probe variants depend on newer kernel/libbpf link types.
  - Some failures are partial and tolerated, especially watchpoints/perf events across CPUs/TIDs.

## `sources/bpftrace/src/attached_probe.h`
- Purpose: public interface for attached-probe abstraction and attach errors.
- Important symbols: `is_return_type`, `progtype`, `progtypeName`, `AttachError`, `AttachedProbe` base class with static `make()`, `link_fd()`, `probe_count()`, `probe()`.
- Dependencies: probe metadata, `BpfProgram`, feature/config result plumbing.
- Integration role: hides probe-type-specific attachment behind one runtime interface.
- Risks: `link_fd()` default `-1` means not every attachment model exposes a persistent fd; callers must not assume one exists.

## `sources/bpftrace/src/benchmark.cpp`
- Purpose: benchmarks pass-manager stages using process CPU time and prints per-pass/aggregate statistics.
- Important symbols: `TimerError::log`, `processor_time()`, `delta()`, `benchmark()`.
- Dependencies: `ast::PassManager`, `PassContext`, AST cloning/restoration, `util::duration_str`.
- Integration role: developer tooling for measuring compiler/pass performance.
- Risks:
  - It re-runs passes on cloned AST state; passes that depend on external side effects or non-clonable state may benchmark oddly.
  - Aggregate variance is treated as sum of independent pass variances; useful operationally, not a rigorous end-to-end distribution.

## `sources/bpftrace/src/benchmark.h`
- Purpose: benchmark API and timer error declaration.
- Important symbols: `TimerError`, `benchmark(std::ostream&, ast::PassManager&)`.
- Integration role: exposes benchmarking as a reusable entrypoint for tooling/CLI.

## `sources/bpftrace/src/bfd-disasm.cpp`
- Purpose: libbfd-based instruction-boundary checker used for uprobe offset safety.
- Important symbols: `BfdDisasm` ctor/dtor, `fprintf_nop`, optional `fprintf_styled_nop`, `is_aligned_buf()`, `BfdDisasm::is_aligned()`.
- Dependencies: libbfd/disassembler APIs, `/proc/self/exe` lookup via `util::get_pid_exe("self")`, file I/O.
- Integration role: implementation of the `IDisasm` interface used by attachment safety checks.
- Risks:
  - Uses host-process architecture metadata (`/proc/self/exe`) to initialize disassembly, so cross-arch or unusual environments may fail.
  - Reads only a small window (`pc + 100`) from the target binary; enough for alignment checks, not full decoding.

## `sources/bpftrace/src/bfd-disasm.h`
- Purpose: declares the libbfd-backed disassembler implementation.
- Important symbols: `class BfdDisasm : public IDisasm`.
- Integration role: pluggable backend for alignment verification.

## `sources/bpftrace/src/bpf_assembler.h`
- Purpose: macro assembler helpers for constructing raw `struct bpf_insn` sequences.
- Important symbols: instruction macros like `BPF_ALU64_REG`, `BPF_MOV64_IMM`, `BPF_LD_IMM64`, `BPF_LD_MAP_FD`, `BPF_LDX_MEM`, `BPF_JMP_IMM`, `BPF_CALL_KFUNC`, `BPF_EXIT_INSN`.
- Dependencies: `<bpf/bpf.h>` instruction encodings.
- Integration role: low-level instruction synthesis, used notably in feature probing (`bpffeature.cpp`).
- Risks: pure macro layer, so misuse is unchecked at compile time beyond struct shape; this is effectively part of the verifier-facing ABI.

## `sources/bpftrace/src/bpfbytecode.cpp`
- Purpose: wraps libbpf `bpf_object`, discovers maps/programs from emitted ELF, loads programs, surfaces verifier failures, and wires global variables/map IDs.
- Important symbols:
  - Errors: `BpfLoadError`, `HelperVerifierError`.
  - Constructors from byte spans.
  - Discovery helpers: `get_global_var_section_name`.
  - Load path: `load_progs()`, `prepare_progs()`, `attach_external()`, `all_progs_loaded()`.
  - Map/program accessors: `getProgramForProbe`, `getMap`, `set_map_ids`, `update_global_vars`, `get_event_loss_counter`.
  - Verifier-log helpers: `check_helper_verifier_error`, `is_log_trimmed`, `is_stack_size_error`.
- Dependencies: libbpf object/program/map APIs, `RequiredResources`, `BTF`, `BPFfeature`, config, global vars subsystem, probe naming helpers.
- Integration role:
  - Primary userspace representation of compiled BPF ELF after LLVM/codegen.
  - Central place where attach metadata is pushed into programs before `bpf_object__load()`.
  - Converts verifier logs into friendlier, domain-specific errors.
- Risks:
  - Map and program discovery depend on naming conventions (`bpftrace_map_name`, generated function names, global-var section matching).
  - Verifier-log pattern matching is heuristic; better errors depend on kernel log wording remaining compatible.
  - `load_progs()` distinguishes program load failures from other object load failures imperfectly.

## `sources/bpftrace/src/bpfbytecode.h`
- Purpose: public interface for the BPF ELF/object wrapper and related load errors.
- Important symbols: `BpfLoadError`, `HelperVerifierError`, `class BpfBytecode`.
- Dependencies: libbpf, `BpfMap`, `BpfProgram`, feature/config/resource types, global vars.
- Integration role: state object carrying loaded or loadable BPF programs/maps across runtime phases.
- Risks: move-only semantics are intentional because `bpf_object` ownership is unique and destructor timing matters.

## `sources/bpftrace/src/bpffeature.cpp`
- Purpose: probes kernel/libbpf capabilities by attempting minimal BPF loads/links and parsing verifier behavior.
- Important symbols:
  - `BPFnofeature::parse()` to disable features manually.
  - Low-level loaders: `try_load_`, `BPFfeature::try_load`, `try_load_btf`.
  - Capability tests: `detect_helper`, `kfunc_allowed`, `has_kfunc`, `detect_prog_type`, `instruction_limit`, `has_d_path`, `has_kprobe_multi`, `has_kprobe_session`, `has_uprobe_multi`, `has_iter`.
  - Reporting helpers: `try_create_link`, `tabulate`, `report`.
- Dependencies: raw BPF instruction macros, kernel version discovery, BTF IDs, tracefs, libbpf program/link creation.
- Integration role: runtime feature detection feeding later codegen and attach-path decisions.
- Risks:
  - Many checks depend on kernel error strings or specific errno values.
  - Feature detection sometimes uses intentionally failing operations (`expected_err` logic) to infer support; this is subtle but deliberate.
  - `BPFnofeature` is copied into `BPFfeature` by value, so disable flags are snapshot state.

## `sources/bpftrace/src/bpffeature.h`
- Purpose: declares kernel capability detection API and cached feature flags.
- Important symbols: macro `DEFINE_HELPER_TEST`, classes `BPFnofeature` and `BPFfeature`.
- Dependencies: libbpf/BPF types and `BTF`.
- Integration role: single capability object shared across attach/codegen decisions.
- Risks: object is intentionally non-copyable/non-movable to avoid duplicated cache state and accidental ownership confusion.

## `sources/bpftrace/src/bpfmap.cpp`
- Purpose: libbpf map wrapper plus helpers for map-type classification and data extraction for printing/statistics.
- Important symbols:
  - `BPF_MAP_TYPES` string-to-kind table.
  - `BpfMap` methods: `collect_keys`, `zero_out`, `clear`, `update_elem`, `lookup_elem`, `resize`, `collect_elements`, `collect_histogram_data`, `collect_tseries_data`.
  - Map kind helpers: `to_string(MapType)`, `get_bpf_map_type(...)`, `get_bpf_map_type_str`, `add_bpf_map_types_hint`, `bpf_map_types_compatible`.
- Dependencies: libbpf map syscalls, `MapInfo`, `OpaqueValue`, histogram/tseries reducers.
- Integration role:
  - Runtime container for normal and internal maps.
  - Knows how to interpret special aggregate map layouts for histograms and time series.
- Risks:
  - Collection walks live kernel maps and tolerates `-ENOENT` races between key enumeration and lookup.
  - Histogram/tseries decoding assumes exact packed key/value layouts from codegen and `MapInfo`.

## `sources/bpftrace/src/bpfmap.h`
- Purpose: declares `BpfMap`, map-related error type, internal map enums, and name translation helpers.
- Important symbols: `BpfMapError`, `BpfMap`, `MapType`, `bpf_map_name()`, `bpftrace_map_name()`.
- Dependencies: libbpf, `MapInfo`, `OpaqueValue`, `SizedType`.
- Integration role: unified map abstraction for runtime operations and pretty-printing.
- Risks: `AT_` prefix translation is a naming contract between bpftrace syntax and libbpf-legal map names.

## `sources/bpftrace/src/bpfprogram.cpp`
- Purpose: wraps a single libbpf program and configures type, attach type, attach target, and autoattach/autoload flags from probe metadata.
- Important symbols: `BpfProgram::set_prog_type`, `set_expected_attach_type`, `set_attach_target`, `set_no_autoattach`, `set_no_autoload`, `fd`, `bpf_prog`.
- Dependencies: probe metadata, `progtype()` from `attached_probe`, `BPFfeature`, `BTF`, config, optional owned `util::FD` for target BPF program IDs.
- Integration role: per-program preparation layer invoked before object load by `BpfBytecode`.
- Risks:
  - Correct expected attach type is essential for fentry/fexit/iter/rawtracepoint and multi-probe modes.
  - Missing BTF can disable autoload instead of hard-failing depending on `config.missing_probes`.
  - `usdt` can be marked `BPF_TRACE_UPROBE_MULTI` in expected-attach-type setup, which is a non-obvious reuse path.

## `sources/bpftrace/src/bpfprogram.h`
- Purpose: public interface for the single-program libbpf wrapper.
- Important symbols: `class BpfProgram`, `set_*` mutators, `fd()`, `bpf_prog()`.
- Dependencies: libbpf, feature/BTF/config/probe metadata.
- Integration role: minimal object used by bytecode loading and probe attachment layers.
