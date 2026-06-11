## `sources/bpftrace/src/ast/passes/codegen_llvm.cpp`
- Purpose: the main AST-to-LLVM/BPF lowering pass. `CodegenLLVM` is a `Visitor<..., ScopedExpr>` that emits LLVM IR for expressions, statements, probes, subprograms, maps, globals, helper calls, and final object-generation pipeline steps.
- Important symbols: `ScopedExpr` is the core lifetime wrapper for SSA values plus deferred cleanup; `getTargetMachine()` builds a singleton BPF target machine; `generate_maps()`/`generate_global_vars()` emit libbpf-style globals; `createLog2Function()`/`createLinearFunction()` synthesize inlined histogram helpers; `createFormatStringCall()`, `createPrintMapCall()`, `createJoinCall()` package async/ringbuf payloads.
- Dependencies/integration: tightly coupled to `IRBuilderBPF`, `DIBuilderBPF`, `TypeMap`, `RequiredResources`, `BPFtrace` runtime resources/config, LLVM IR/pass APIs, and libbpf expectations for `.maps`, license, and object layout. `compile()` is the pass entrypoint; bottom-of-file pass factories wire init, compile, bitcode linking, verification, optimization, object emission, IR dump, and asm dump.
- Risks/study notes: this file carries a lot of semantic policy, not just codegen. Lifetime correctness is manual and subtle; `AssignVarStatement` explicitly `disarm()`s array/ctype temporaries, leaking frame storage by design and calling it a bug. Control-flow emission for probes/loops/ifs is highly stateful (`ctx_`, `scope_`, `current_attach_point_`, `loops_`, `inside_subprog_`), so read it alongside earlier AST-normalization passes. LLVM-version `#if` gates and many helper abstractions mean behavior depends on both bpftrace typing and builder implementations not shown here.

## `sources/bpftrace/src/ast/passes/codegen_llvm.h`
- Purpose: declares the compile-stage pass API and the state objects passed between stages.
- Important symbols: `CompileContext` owns the shared `llvm::LLVMContext`; `CompiledModule` wraps the generated `llvm::Module`; `BpfObject` wraps emitted ELF bytes; `AllCompilePasses()` fixes the normal order: compile, link bitcode, verify, optimize, emit object, gather extern objects, final link.
- Dependencies/integration: depends on the generic pass manager plus `link.h`; consumers can assemble the whole backend pipeline from these factories.
- Risks/study notes: pass ordering is contractual here. `CreateVerifyPass()` runs before `CreateOptimizePass()`, so optimization is assumed not to introduce invalid IR; `CreateExternObjectPass()`/`CreateLinkPass()` are backend-link steps, not AST steps.

## `sources/bpftrace/src/ast/passes/collect_nodes.h`
- Purpose: small generic visitor utility for collecting all descendant nodes of a chosen AST type.
- Important symbols: `CollectNodes<NodeT>` stores matches as `std::reference_wrapper<NodeT>` and applies an optional predicate via `visit(T&, std::function<bool(const NodeT&)>)`.
- Dependencies/integration: relies only on the shared `Visitor` framework, so it is a reusable analysis helper for later passes/tests.
- Risks/study notes: `nodes_` is never cleared automatically, so repeated reuse of one collector instance accumulates prior matches; `pred_` is mutable instance state, so the helper is intentionally single-threaded and single-traversal in style.

## `sources/bpftrace/src/ast/passes/config_analyser.cpp`
- Purpose: applies `config = { ... }` assignments from the AST into the live `BPFtrace` config object.
- Important symbols: `ConfigAnalyser::visit(AssignConfigVarStatement&)` warns for `DEPRECATED_CONFIGS`, calls `config_->set()` via `std::visit`, and loops on `RenameError` so renamed keys can still land on the current config name.
- Dependencies/integration: depends on AST assignment nodes, `BPFtrace`, and config error handling; `CreateConfigPass()` also calls `config_->load_environment()` after AST-config application.
- Risks/study notes: this pass mutates runtime configuration during analysis, so later passes observe the updated config. Rename handling is iterative, which supports chained renames, but all error reporting is attached back to the originating AST node.

## `sources/bpftrace/src/ast/passes/config_analyser.h`
- Purpose: public declaration for the config-analysis pass.
- Important symbols: only `CreateConfigPass()`.
- Dependencies/integration: plugs into the pass manager; the implementation side-effects `BPFtrace::config_`.
- Risks/study notes: behavior is entirely in the `.cpp`; this header is only pipeline surface area.

## `sources/bpftrace/src/ast/passes/control_flow_analyser.cpp`
- Purpose: validates control-flow legality, injects implicit terminators, and rewrites unreachable code so later passes still see it for typing/inference.
- Important symbols: `JumpDisallowed<...>` bans `break`/`continue`/`return` in specific scopes; `ControlFlowAnalyser<Ts...>` answers whether a subtree definitely terminates for a given jump set; `inject_jump()` appends synthetic jumps or wraps expressions into block expressions; `ExitReturn` rewrites `exit(...)` into `exit; return`.
- Dependencies/integration: operates directly on AST nodes and produces the sentinel `ControlFlowChecked` state used by codegen. It is a normalization pass: probes/subprogs get implicit `return`, loops get implicit `continue`/`break` structure, unreachable statements become an `if (true) ... else dead_code` form.
- Risks/study notes: the pass mutates AST shape aggressively, so later analyses must tolerate synthetic `IfExpr`/`BlockExpr` nodes and dead-code branches. There is a likely typo `viist(Range &range)` which means the intended specialized overload is not actually registered under `visit`; that is worth checking in the base visitor behavior.

## `sources/bpftrace/src/ast/passes/control_flow_analyser.h`
- Purpose: declares the control-flow normalization pass and its completion marker state.
- Important symbols: `ControlFlowChecked` is an empty state tag indicating the AST has been normalized for control flow; `CreateControlFlowPass()` constructs the pass.
- Dependencies/integration: later passes, notably codegen, can require this state instead of re-checking control flow themselves.
- Risks/study notes: the header encodes the pass contract more than logic; the important detail is that control-flow fixes are in-place AST edits, not a separate IR.

## `sources/bpftrace/src/ast/passes/deprecated.cpp`
- Purpose: central deprecation diagnostics for language builtins/calls/control-flow features.
- Important symbols: `DeprecatedName` models old/new names and version windows; `check()` emits warnings or errors; current tables only mark `sarg*` as deleted and warn that `while` loops are deprecated; `DEPRECATED_CALLS` is presently empty.
- Dependencies/integration: pure AST visitor pass; diagnostics are attached directly to offending nodes.
- Risks/study notes: this is policy-by-table. Adding deprecations is straightforward, but coverage is only as good as the hardcoded lists. The `while` warning is semantic guidance tied to verifier-boundedness, not a parser restriction.

## `sources/bpftrace/src/ast/passes/deprecated.h`
- Purpose: public declaration for the deprecation pass.
- Important symbols: `CreateDeprecatedPass()`.
- Dependencies/integration: pass-manager surface only.
- Risks/study notes: no local logic; all behavior lives in the implementation tables and visitor.

## `sources/bpftrace/src/ast/passes/field_analyser.cpp`
- Purpose: resolves struct/field/type information early enough to drive later typing, BTF/DWARF collection, and clang/BTF fallback requests.
- Important symbols: `FieldAnalyser` tracks a rolling `sized_type_`, probe context (`probe_type_`, `prog_type_`, `attach_func_`, `probe_`), and local `var_types_`; `resolve_fields()` asks DWARF first, then BTF; `resolve_type()` resolves parsed type references for `sizeof`, `offsetof`, and `typeof`.
- Dependencies/integration: depends on `BPFtrace` type stores (`btf_`, `structs`, `btf_set_`), attach-point DWARF lookup, and AST nodes like `Builtin`, `FieldAccess`, `Cast`, `Assign*`. It bridges unresolved AST references to either concrete `SizedType` info or “ask clang/BTF later” via `btf_set_`.
- Risks/study notes: `args` handling is stateful via `has_builtin_args_`, so `args.field` resolution depends on traversal order. In `visit(Probe)`, per-attach-point metadata is overwritten in a loop before visiting the shared body; if attach points differ materially, the last attach point wins for fields like `ctx`/iterator type.

## `sources/bpftrace/src/ast/passes/field_analyser.h`
- Purpose: public declaration for the field-analysis pass.
- Important symbols: `CreateFieldAnalyserPass()`.
- Dependencies/integration: pipeline surface only; downstream passes rely on its side effects on `BPFtrace` type-resolution sets.
- Risks/study notes: none in the header itself.

## `sources/bpftrace/src/ast/passes/fold_literals.cpp`
- Purpose: constant-folding and compile-time simplification for AST expressions, including positional params, `comptime`, tuple/record comparisons, and some builtin/call special cases.
- Important symbols: `LiteralFolder` returns `std::optional<Expression>` replacements; `eval_binop()` performs overflow-aware arithmetic on `uint64_t`/`int64_t`; `compare_literal_exprs()` handles tuples/records recursively; `fold()` overloads expose whole-AST or single-expression folding.
- Dependencies/integration: depends on AST construction via `ASTContext`, optional `BPFtrace` access for positional parameters and `__builtin_usermode`, and runs as an AST-rewriting pass before later typing/codegen.
- Risks/study notes: the pass is intentionally conservative and leaves non-hermetic expressions alone. There are suspicious boolean/string folds: for string `LAND`/`LOR`, the code checks `rs->value.empty()` where normal truthiness would usually be `!empty()`, which looks worth auditing. Folding also attaches overflow diagnostics (`FLOW_ERROR`) early, so later passes may see already-partially-simplified trees with errors.

## `sources/bpftrace/src/ast/passes/fold_literals.h`
- Purpose: declares literal-folding APIs for both ad hoc expression folding and full-pass execution.
- Important symbols: `fold(ASTContext&, Expression&)`, `fold(ASTContext&)`, `eval_bool(Expression)`, `CreateFoldLiteralsPass()`.
- Dependencies/integration: this header is used both by the pass pipeline and by later passes that synthesize/rewrite expressions and want to re-fold them.
- Risks/study notes: `eval_bool` assumes the input is already a literal-like expression and will `LOG(BUG)` otherwise.

## `sources/bpftrace/src/ast/passes/import_scripts.cpp`
- Purpose: merges already-resolved imported script ASTs into the current root AST.
- Important symbols: `import_ast()` clones imported C statements, map decls, functions, macros, and probes; it reverses `root->probes` before and after append so imports preserve a partial ordering where imported probes initialize earlier.
- Dependencies/integration: depends on `Imports` from the resolve-imports stage and the AST `clone()` helper. Two passes split import timing by `obj.internal`.
- Risks/study notes: only probe ordering gets special treatment; other declarations are simple append operations, so name collisions/shadowing behavior is delegated to later resolution. Diagnostics from imported ASTs are moved into the main AST.

## `sources/bpftrace/src/ast/passes/import_scripts.h`
- Purpose: declares the two script-import passes.
- Important symbols: `CreateImportInternalScriptsPass()` and `CreateImportExternalScriptsPass()`.
- Dependencies/integration: explicitly depends on the prior `Imports` state from resolve-imports.
- Risks/study notes: ordering between the internal and external variants matters to the final merged AST but is not encoded here.

## `sources/bpftrace/src/ast/passes/link.cpp`
- Purpose: final object-link stage that combines the just-emitted BPF object with any imported external object files.
- Important symbols: `CreateExternObjectPass()` converts resolved imported objects into `BpfExternObjects`; `CreateLinkPass()` short-circuits when there are no extern objects, otherwise writes temp files, uses `bpf_linker__new/add_file/finalize`, then reloads linked bytes into `BpfBytecode`.
- Dependencies/integration: depends on `BpfObject` from codegen/object emission, `Imports` object paths, `util::TempDir`, libbpf’s linker API, and `scopeguard` for cleanup.
- Risks/study notes: error reporting uses `errno` even though libbpf calls also return explicit status codes, so diagnostics may be lossy or misleading. The implementation is disk-backed rather than in-memory, which is simpler but adds temp-file I/O and filesystem failure modes.

## `sources/bpftrace/src/ast/passes/link.h`
- Purpose: declares external-object/link states and link-pass error type.
- Important symbols: `BpfExternObjects` carries filesystem paths; `LinkError` formats `"linking <origin>: <strerror(err)>"`; `CreateExternObjectPass()` and `CreateLinkPass()` expose the backend link stages.
- Dependencies/integration: ties the generic pass manager to filesystem paths and `Result<>`-based error propagation.
- Risks/study notes: `LinkError` preserves only a path-like origin plus integer error code, so any richer libbpf context must be handled elsewhere if needed.
