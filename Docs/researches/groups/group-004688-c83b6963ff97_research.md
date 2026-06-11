## `sources/bpftrace/src/ast/irbuilderbpf.cpp`
- Purpose: implements `IRBuilderBPF`, a bpftrace-specific LLVM IR builder that wraps raw LLVM emission with BPF helper calls, stack/scratch-buffer allocation policy, runtime error reporting, and verifier-aware codegen patterns.
- Important symbols/config: `selectProbeReadHelper()` picks kernel/user/legacy helpers from `AddrSpace`; `CreateAllocaBPF*()` hoists allocas to function entry and enforces small stack allocations; `createAllocation()` switches between stack and global scratch buffers using `bpftrace_.config_->on_stack_limit`; `CreateMemsetBPF()`/`CreateMemcpyBPF()` switch at `>512` bytes to helper-based implementations; `GetType()`/`GetMapValueType()` translate `SizedType` into LLVM layouts; `CreateHelperCall()` records helper-use locations and can mark helpers pure.
- Dependencies: heavy LLVM IR API use (`Module`, `FunctionType`, `StructType`, `BasicBlock`, intrinsics), bpftrace runtime state (`BPFtrace`, `AsyncIds`, global vars/resources/config), architecture helpers (`arch::Host::*`), async event schemas, map types, and Linux BPF helper IDs.
- Integration role: this is the central bridge from semantic AST/codegen passes into verifier-friendly BPF IR. It also embeds runtime diagnostics into ringbuf events, manages per-CPU/global scratch layouts, map access, probe reads, recursion-prevention state, stack capture, register reads, and helper wrappers used by later codegen.
- Risks: many invariants are enforced only by `assert()`/`LOG(BUG)`; helper purity annotations are dangerous if wrong; pointer-width adaptation for traced code vs BPF-side `i64` is subtle; some control-flow helpers create many blocks and depend on correct insertion-point discipline; scratch-buffer indexing relies on `MAX_CPU_ID` being `2^N-1`; warning suppression changes whether helper failures surface.
- Study notes: follow allocation path first (`CreateAllocaBPF` vs `createScratchBuffer`), then helper wrappers (`CreateProbeRead*`, map ops, output), then verifier workarounds (`CreateSafeGEP`, checked div/mod, helper-based memset/memcpy, recursion maps). Header and cpp must be read together because several behaviors are documented only in declarations/comments.

## `sources/bpftrace/src/ast/irbuilderbpf.h`
- Purpose: declares the BPF-specific IR builder surface used by AST/codegen passes.
- Important symbols/config: public API covers type lowering, map access, helper calls, probe reads, output, builtin/context extraction, runtime errors, safe pointer arithmetic, min/max, checked binops, and allocation helpers. `CREATE_ATOMIC_RMW` normalizes LLVM atomic-RMW construction. `preserve_static_offset_` caches the LLVM intrinsic declaration for verifier-safe GEPs.
- Dependencies: inherits from `llvm::IRBuilder<>`; depends on AST types (`Binop`, `Location`), `AsyncIds`, `BPFtrace`, and `SizedType`/`StackType`.
- Integration role: the header is effectively the contract between semantic/codegen passes and low-level BPF IR emission. Comments explain important invariants, especially lifetime handling and pointer-size rules.
- Risks: declarations expose a large, stateful API; misuse can easily produce unverifiable IR. One private overload `createPerCpuMapLookup(..., PointerType *val_ptr_ty, ...)` is declared here but not shown in the provided cpp, so its behavior lives elsewhere.
- Study notes: the comments around `CreateLifetimeEnd`, `CreateProbeRead`, `CreateSafeGEP`, `getPointerStorageTy`, and `HasTerminator` are high-signal because they encode the verifier/LLVM constraints the implementation is built around.

## `sources/bpftrace/src/ast/location.cpp`
- Purpose: implements formatting, merging, ordering, and source-context extraction for AST source locations.
- Important symbols/config: `SourceLocation::source_location()` formats `file:line:col-col` or `file:start-end`; `source_context()` returns either full multi-line context or a single-line plus highlight marker line with tab expansion; `operator+` merges two locations conservatively; `Location operator+` creates chained “expanded from” context.
- Dependencies: `ASTSource` contents via `source_->filename` and `source_->lines_`; `LocationChain` from `location.h`.
- Integration role: this powers diagnostics and macro/expansion provenance. The ordering operators are used to find “first reasonable matching node” by preferring smaller spans when starts match.
- Risks: assumes line indices remain valid against `source_->lines_`; context rendering expands tabs to 4 spaces, which is a formatting policy baked into diagnostics; `operator+` asserts shared source consistency once both sides have sources.
- Study notes: the ordering semantics are nontrivial and matter for metadata attachment; `Location + expansion` does not merge spans, it wraps existing location history.

## `sources/bpftrace/src/ast/location.h`
- Purpose: defines lightweight `SourceLocation` plus richer linked `LocationChain` used across AST nodes and diagnostics.
- Important symbols/config: `SourceLocation::Position`, cursor mutation helpers (`advance_lines`, `advance_columns`, `trim`, `rewind_columns`), comparison operators, `Location` alias (`shared_ptr<LocationChain>`), and `LocationChain::Context` for parent/context messages.
- Dependencies: only standard library types plus forward declarations for `ASTSource`/`ASTContext`.
- Integration role: this is foundational infrastructure for parser-generated spans, error reporting, and expansion chains across passes.
- Risks: `SourceLocation` is mutable and publicly exposes `begin`/`end`; callers must preserve invariants manually. `LocationChain` stores parent/context messages as mutable streams, so diagnostics assembly depends on external discipline.
- Study notes: distinguish `SourceLocation` (plain span) from `Location`/`LocationChain` (span plus ancestry and contexts). Parser code mutates `SourceLocation`; later passes typically compose `Location`.

## `sources/bpftrace/src/ast/pass_manager.cpp`
- Purpose: implements pass-context teardown, pass registration checks, and simple pass iteration.
- Important symbols/config: `PassContext::~PassContext()` destroys stored states in reverse insertion order; `ok()` short-circuits future passes if an `ASTContext` exists with failing diagnostics; `PassManager::add()` validates declared input/output graph soundness before execution.
- Dependencies: `ASTContext` for diagnostic state, `LOG(BUG)` for invariant failures, `Result<>`.
- Integration role: enforces a linear pass pipeline with explicit typed inputs/outputs and early-stop-on-diagnostics behavior.
- Risks: `type_names_` and type IDs are global static registries; no locking is shown around `type_names_`. Registration bugs are fatal. Reverse destruction implies passes may rely on state destructor ordering.
- Study notes: this file is small but important for lifecycle assumptions; combine it with the header templates to understand how lambdas become typed passes.

## `sources/bpftrace/src/ast/pass_manager.h`
- Purpose: defines the typed pass framework: `PassContext`, `State<>`, `Pass`, and `PassManager`.
- Important symbols/config: `PassContext::TypeId<T>` assigns stable integer IDs per state type; `State<"name">` gives compile-time named state classes; `Pass::create()` infers pass inputs/outputs from lambda signatures and wraps void/non-`Result` returns; `PassManager::run()` stops executing passes once `ctx.ok()` becomes false.
- Dependencies: `util::TypeName`, `util::Result`, standard functional/type-traits machinery.
- Integration role: this is the composition mechanism for the AST pipeline. It lets passes consume typed prior state, emit one typed output, or mutate shared external state references.
- Risks: `PassContext::get()` returns references from type-erased storage and BUGs on absence; `put(T&)` stores external references with out-of-band lifetime; output uniqueness is global across the pipeline, so duplicate state producers are rejected.
- Study notes: the lambda signature is the API: input parameter references define dependencies, return type defines produced state. This header is the main place to understand pass wiring.

## `sources/bpftrace/src/ast/passes/ap_probe_expansion.cpp`
- Purpose: analyzes attach points for expansion strategy, optionally merges matching kprobe/kretprobe pairs into session probes, then expands attach points and multi-attach probes.
- Important symbols/config: `ExpansionAnalyser` chooses `ExpansionType::{NONE,FULL,MULTI,SESSION}` using probe type, wildcards, language, feature flags (`has_kprobe_multi`, `has_uprobe_multi`, `has_kprobe_session`), and special cases like `__builtin_probe`; `SessionExpander` merges eligible kprobe+kretprobe pairs into an `IfExpr(__session_is_return, ...)`; `ProbeAndApExpander` expands attach points via `ProbeMatcher` and enforces `max_bpf_progs`.
- Dependencies: AST cloning/building, `ProbeMatcher`, feature detection on `BPFtrace`, `FunctionInfo`, wildcard helpers.
- Integration role: this sits between parsed attach points and later semantic/codegen passes, turning abstract/wildcarded probes into concrete or multi-attach forms while keeping program-count limits and session optimization.
- Risks: session expansion only handles exact single-match kprobe/kretprobe pairs; attach-point mutation and probe erasure are order-sensitive; wildcard target expansion for uprobes groups by expanded target and resets function names, which is subtle state rewriting.
- Study notes: read in three phases: decision (`ExpansionAnalyser`), kprobe-session merge (`SessionExpander`), physical AST duplication (`ProbeAndApExpander`). `ExpansionResult` is the persistent side channel later passes can inspect.

## `sources/bpftrace/src/ast/passes/ap_probe_expansion.h`
- Purpose: declares attach-point expansion modes and the pass output state that records expansion decisions and expanded function lists.
- Important symbols/config: `ExpansionType` enum documents three expansion models plus `NONE`; `ExpansionResult` maps `AttachPoint*` to expansion type and to `std::set<std::string>` of expanded functions.
- Dependencies: AST node types and pass framework.
- Integration role: this is the typed state emitted by `CreateProbeAndApExpansionPass()` and consumed indirectly by later compilation stages that need to know how a probe was expanded.
- Risks: keyed by raw `AttachPoint*`; correctness depends on node identity stability after transformations.
- Study notes: expanded function storage is only a set of strings, not richer metadata; for multi/session expansions, this is the only visible retained expansion payload here.

## `sources/bpftrace/src/ast/passes/args_resolver.cpp`
- Purpose: resolves the `args` builtin and `__builtin_retval` support into concrete struct definitions for supported probe types.
- Important symbols/config: `ArgsResolver::resolve_args(const AttachPoint&)` dispatches by probe type: BTF for `fentry/fexit` and `rawtracepoint`, tracepoint format parsing for `tracepoint`, DWARF for `uprobe`; uprobe rejects stack-passed arguments by comparing field count against `arch::Host::arguments().size()`.
- Dependencies: `BPFtrace` BTF and DWARF interfaces, `TracepointFormatParser`, `probe_types`, architecture register conventions, diagnostics/result machinery.
- Integration role: populates `bpftrace_.structs` with the resolved args record under `probe.args_typename()`, enabling later type checking/codegen for `args.*`.
- Risks: assumes probes are already fully expanded to a single attach point; ambiguous/missing `args_typename()` becomes an error; uprobe support depends on debuginfo and excludes stack-passed args entirely.
- Study notes: this pass does not rewrite AST uses of `args`; it only ensures the backing struct type exists in the struct registry.

## `sources/bpftrace/src/ast/passes/args_resolver.h`
- Purpose: declares the args-resolver pass and its custom error type.
- Important symbols/config: `ArgParseError` captures probe name, optional argument name, and detail, then formats a targeted diagnostic in `log()`.
- Dependencies: pass manager and LLVM `ErrorInfo`.
- Integration role: provides structured errors for failures coming from BTF/DWARF/tracepoint argument extraction.
- Risks: error class is narrow and message-only; no extra machine-readable fields beyond the stored strings.
- Study notes: useful mostly as an interface file; actual resolution policy is entirely in the cpp.

## `sources/bpftrace/src/ast/passes/attachpoint_passes.cpp`
- Purpose: parses raw attach-point strings into structured `AttachPoint` fields, validates probe-type-specific constraints, resolves some targets eagerly, and provides the parse/check passes.
- Important symbols/config: `AttachPointChecker` contains most semantic validation by provider; `AttachPointParser` handles lexing by `:`/`@`, positional parameter substitution (`$N`), probe-type wildcard expansion, and per-provider parsers such as `kprobe_parser`, `uprobe_parser`, `usdt_parser`, `fentry_parser`, `iter_parser`, `raw_tracepoint_parser`; several behaviors depend on `safe_mode_`, `missing_probes`, PID context, BTF availability, DWARF, and architecture watchpoint capabilities.
- Dependencies: `BPFtrace`, `FunctionInfo`, `ProbeMatcher`, user/kernel symbol info, DWARF/BCC helpers, filesystem/path helpers, wildcard/string/int parsing utilities, architecture helpers.
- Integration role: this is the front door from textual probe specifiers into normalized AST attach-point data. It also performs early path/module resolution, duplicate TEST/BENCH name detection, and some listing-oriented wildcard expansion.
- Risks: parsing is stateful and highly provider-specific; some errors become warnings or skips depending on `ignore_invalid`, `missing_probes`, and `safe_mode_`; wildcard probe-type expansion may replace one attach point with many; source-location uprobes depend on DWARF and forbid wildcards.
- Study notes: split mental model into lexing, provider expansion, provider-specific parsing, then checker validation. The parser both normalizes and mutates raw user input, including replacing targets with resolved absolute paths.

## `sources/bpftrace/src/ast/passes/attachpoint_passes.h`
- Purpose: declares `FunctionInfo`, `AttachPointParser`, and the parse/check pass factories.
- Important symbols/config: `FunctionInfo` is pass state wrapping references to `symbols::KernelInfo` and `symbols::UserInfo`; `AttachPointParser` exposes only `parse()`, with private per-provider parsing helpers and parser state (`parts_`, `errs_`, `new_attach_points`, `has_iter_ap_`).
- Dependencies: AST/pass framework, `BPFtrace`, kernel/user symbol interfaces.
- Integration role: provides the typed symbol-information dependency consumed by attach-point passes and documents parser decomposition.
- Risks: `FunctionInfo` stores references, so lifetime is external; `AttachPointParser` keeps mutable per-attach-point state and a non-owning `AttachPoint*`.
- Study notes: if tracing pass dependencies, `FunctionInfo` is the state object to look for in the pipeline.

## `sources/bpftrace/src/ast/passes/builtins.cpp`
- Purpose: validates builtin usage by probe context and folds a subset of compile-time builtins/calls into literal AST nodes.
- Important symbols/config: `Builtins::check()` folds `__builtin_arch`, `__builtin_safe_mode`, `__builtin_probe`, `__builtin_probetype`, `__builtin_elf_is_exe`, `__builtin_elf_ino`; `visit(Call&)` folds `__builtin_signal_num`, `__builtin_kfunc_exist`, `__builtin_kfunc_allowed`, `__builtin_is_literal`; `visit(Builtin&)` validates contextual builtins such as `ctx`, `__builtin_func`, `__builtin_retval`, `argN`, `__builtin_usermode`, and `args`.
- Dependencies: AST visitor/mutation, probe-type to BPF prog-type mapping, architecture calling convention helpers, kernel feature flags, signal-name mapping, path helpers.
- Integration role: this pass is both semantic validation and constant folding. It keeps many builtin checks close to probe semantics before later typing/codegen.
- Risks: probe-sensitive checks rely on `top_level_node_` being a `Probe`; some compile-time builtins intentionally remain deferred because probe expansion timing matters; `for` loops explicitly ban `argN`/`retval` because callback context lacks BPF ctx plumbing.
- Study notes: separate “folded now” builtins from “validated only” builtins. The pass mutates AST expressions in place when folding succeeds.

## `sources/bpftrace/src/ast/passes/builtins.h`
- Purpose: declares the builtin-validation/folding pass.
- Important symbols/config: only `CreateBuiltinsPass()`.
- Dependencies: pass framework.
- Integration role: minimal pass registration surface for the logic in `builtins.cpp`.
- Risks: none beyond the implementation it exposes.
- Study notes: header is intentionally thin; all semantics live in the cpp.

## `sources/bpftrace/src/ast/passes/c_macro_expansion.cpp`
- Purpose: expands simple C macros from parsed C definitions into AST expressions.
- Important symbols/config: `CMacroExpander::visit(Expression&)` only handles bare `Identifier` nodes whose names exist in `c_definitions_.macros`; it reparses the macro text as an expression via a fresh `ASTContext`/`Parser`, clones the parsed AST into the main context, and tracks `active_` names to detect recursive expansion.
- Dependencies: `CDefinitions`, AST cloning, parser, visitor, string joining utility.
- Integration role: bridges Clang-collected macro definitions into bpftrace expression AST after C definitions have been parsed.
- Risks: supports only raw identifier macros, not function-like macros; reparsing means malformed macro bodies surface as expansion errors at use sites; recursion detection is name-stack based.
- Study notes: this is deliberately narrow. It is best read as “macro constant expansion” rather than full C preprocessor emulation.

## `sources/bpftrace/src/ast/passes/c_macro_expansion.h`
- Purpose: declares the C-macro expansion pass.
- Important symbols/config: only `CreateCMacroExpansionPass()`.
- Dependencies: pass framework.
- Integration role: thin registration wrapper around macro-to-AST expansion logic.
- Risks: none visible here.
- Study notes: implementation-only behavior is in the cpp.

## `sources/bpftrace/src/ast/passes/clang_build.cpp`
- Purpose: compiles imported C source snippets into BPF-targeted LLVM modules and object code, using an in-memory VFS plus Clang codegen.
- Important symbols/config: `build()` constructs a VFS containing the source file, bundled stdlib headers, imported headers, and generated `vmlinux.h`; invokes Clang with `-O2`, `-Iinclude`, architecture `-D` macros, `Triple = "bpf"`, and full debug info; output is written through `MemFd`; the pass returns `BitcodeModules::Result` containing both LLVM `Module` and emitted object bytes.
- Dependencies: Clang frontend/codegen APIs, LLVM VFS/memory buffers, architecture defs, `CompileContext`, imports state, stdlib embedded C files, BTF-derived `vmlinux.h`, memfd utilities.
- Integration role: this is the imported-C compilation stage feeding bitcode/object artifacts into the broader compilation pipeline.
- Risks: LLVM/Clang version compatibility is handled with many `#if LLVM_VERSION_MAJOR` branches; object generation depends on memfd support; warnings are attached to AST nodes as hints, but hard build failures are per-import errors.
- Study notes: important boundary: unlike `clang_parser.cpp`, this file targets full code generation for imported C sources, not just parsing type definitions.

## `sources/bpftrace/src/ast/passes/clang_build.h`
- Purpose: declares the Clang-build pass output container and its error type.
- Important symbols/config: `BitcodeModules` is pass state holding a vector of `{ module, object, loc }`; `ClangBuildError` wraps a string message for LLVM-style error propagation.
- Dependencies: LLVM `Module`, location types, pass framework.
- Integration role: defines the typed state emitted by imported-C codegen and consumed by later link/codegen stages.
- Risks: `BitcodeModules::Result` couples heavyweight IR and object blobs; memory ownership is explicit but potentially expensive.
- Study notes: `loc` is preserved per module, so downstream stages can attribute build/link failures back to the originating import.

## `sources/bpftrace/src/ast/passes/clang_parser.cpp`
- Purpose: parses user C definitions and generated BTF-backed headers with libclang, then extracts macros, enums, and struct field layouts into bpftrace’s type registries.
- Important symbols/config: `ClangParserHandler` owns libclang index/TU and diagnostics; `parse()` builds an unsaved main header plus embedded stdlib headers and optional generated BTF header, configures include paths and `-DBPFTRACE_HAVE_BTF`, detects BTF redefinition conflicts, iteratively resolves incomplete record/enum types and unknown typedefs from BTF, then walks the TU to collect macros, enums, and struct fields; `get_sized_type()` maps Clang types into `SizedType`.
- Dependencies: libclang C API, embedded stdlib headers, system include discovery, `BPFtrace` BTF/struct registries, AST program C statements, utility subprocess/path/string helpers.
- Integration role: this is the type-ingestion stage for `struct`/`enum`/`#define` content written in scripts or imports. It populates `CDefinitions` and `bpftrace.structs`, enabling later semantic analysis and codegen.
- Risks: substantial complexity around BTF fallback/conflict handling; parsing depends on system include discovery and installed `clang-$LLVM_VERSION_MAJOR`; unknown typedef and incomplete-type recovery are iterative best-effort loops; forward declarations and overrides in struct storage are subtle.
- Study notes: distinguish two outputs: `definitions` (macros/enums for AST use) and side effects on `bpftrace.structs` (field/type layouts). The BTF conflict rule is strict: once user definitions redefine kernel/BTF types, generated BTF types are disabled.

## `sources/bpftrace/src/ast/passes/clang_parser.h`
- Purpose: declares the parsed-C-definition state and Clang parse pass.
- Important symbols/config: `CDefinitions` stores macros, enum variant-to-value/name mapping, and enum-name-to-value-to-variant reverse mapping; `ClangParseError` is a generic parse failure type.
- Dependencies: pass framework and standard map containers.
- Integration role: this is the typed output consumed by passes like C macro expansion and potentially enum-resolution logic.
- Risks: `ClangParseError` is intentionally generic; detailed diagnostics stay on AST nodes / logs rather than in the error object.
- Study notes: `CDefinitions` only captures macro/enum data. Struct/field layouts are handled as side effects through `bpftrace.structs`, not stored in this state.
