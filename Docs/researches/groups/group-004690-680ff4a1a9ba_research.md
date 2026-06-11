## `sources/bpftrace/src/ast/passes/loop_return.cpp`
- Purpose: rewrites `return` inside `for`/`while` bodies into loop-safe control flow by storing an optional return value in synthetic variables, then breaking outward until a non-loop context can emit the real `return`.
- Important symbols: `LoopReturn`, `loop_depth_`, `loop_return_`, `get_return_var()` -> `__return_value`, `get_return_set_var()` -> `__return_value_set`, and `inject()` which prepends declarations/initialization into `Probe`/`Subprog` blocks.
- Dependencies/integration: uses AST node builders from `ASTContext`, `Visitor`, and `Jump`/`BlockExpr`/`IfExpr` nodes; scheduled in parse passes before control-flow analysis, so later passes see normalized loop exits.
- Risks/study notes: mixed `return`/`return value` usage inside one loop is rejected as inconsistent; nested loops are handled by repeated `break` injection; reserved temp names are hard-coded and rely on compiler-internal naming discipline; comments explain a verifier-driven workaround where `__return_value_set` must be an integer, not a boolean.

## `sources/bpftrace/src/ast/passes/loop_return.h`
- Purpose: declares `CreateLoopReturnPass()`.
- Integration role: factory-only header for the loop-return normalization pass.
- Study note: no local config/state types exposed here; all behavior lives in the `.cpp`.

## `sources/bpftrace/src/ast/passes/macro_expansion.cpp`
- Purpose: builds a macro registry, validates definitions, expands macro calls/identifiers, and applies macro hygiene rules.
- Important symbols: `MacroLookupError`, `MacroRegistry::create()/lookup()`, `distance()` for overload-style matching, `MacroExpander`, `expand_macro()`, and `CreateMacroExpansionPass()`.
- Dependencies/integration: depends on AST cloning, `Visitor`, `ASTContext`, and pass state return of `MacroRegistry`; runs before later semantic passes so expanded AST is the canonical input.
- Risks/study notes: duplicate macro arg names are rejected separately for vars/maps; bare identifiers are intentionally not expanded in type contexts (`sizeof`, `offsetof`, `typeof`) unless passed as macro expression arguments; recursive expansion is blocked via `stack_`; hygiene renames local vars but forbids unhygienic map access unless passed explicitly.

## `sources/bpftrace/src/ast/passes/macro_expansion.h`
- Purpose: declares macro-expansion state and API.
- Important symbols: `MacroLookupError`, `MacroRegistry` as `State<"macro-registry">`, `expand_macro()`, `CreateMacroExpansionPass()`.
- Integration role: exposes reusable registry/one-off expansion helper for later passes such as map sugar and type transforms.
- Study note: comments clarify that recursive macros are not recursively expanded automatically; callers may need bounded re-expansion.

## `sources/bpftrace/src/ast/passes/map_sugar.cpp`
- Purpose: normalizes sugared map syntax: default scalar key insertion, alias rewrites, assignment-call rewrites (`@x = count()`), and `is_scalar()` folding.
- Important symbols: `getAssignRewriteFuncs()`, `getRawMapArgFuncs()`, `MapDefaultKey`, `MapFunctionAliases`, `MapAssignmentCall`, `MapAssignmentCheck`, `MapScalarCheck`.
- Dependencies/integration: uses `MacroRegistry` to expand `__deprecated_delete`, returns `MapMetadata`, and runs after macro expansion and before resource/type consumers that need consistent map forms.
- Risks/study notes: the pass is intentionally multi-phase because map scalar-vs-indexed consistency must be inferred before rewriting `typeof`; raw-map functions exempt first-arg desugaring; inconsistent scalar/indexed usage is recorded in metadata rather than reported immediately, so downstream pruning can remove dead-code cases first.

## `sources/bpftrace/src/ast/passes/map_sugar.h`
- Purpose: declares map-sugar metadata and pass entrypoints.
- Important symbols: `MapMetadata` stores `scalar` classification plus deferred error-node sets (`bad_scalar_access`, `bad_iterator`, etc.), and helper accessors for rewrite-function sets.
- Integration role: shared state consumed later by resource analysis and likely later validators.
- Study note: deferred error tracking is explicit design to avoid reporting errors on compile-time-pruned branches.

## `sources/bpftrace/src/ast/passes/named_param.cpp`
- Purpose: rewrites `getopt(...)` calls into map accesses and collects default-value/type metadata for named parameters.
- Important symbols: `NamedParamPass`, `used_args`, `defaults`, `CreateNamedParamsPass()`.
- Dependencies/integration: depends on `BPFtrace` config (`max_strlen`) for string type sizing and returns `NamedParamInfo` state later consumed by resource analysis/global var setup.
- Risks/study notes: only literal defaults are accepted (`bool`, string, integer, negative integer); repeated uses of the same option must keep identical default and description; transformed expression becomes `@name[0]`, so this pass assumes map-based runtime storage.

## `sources/bpftrace/src/ast/passes/named_param.h`
- Purpose: declares named-parameter pass output.
- Important symbols: `NamedParamInfo` with `defaults` and `map_val_types`, plus `CreateNamedParamsPass()`.
- Integration role: state carrier between AST rewriting and later resource/codegen stages.
- Study note: map value typing is tracked separately from default metadata.

## `sources/bpftrace/src/ast/passes/parse_passes.h`
- Purpose: defines the canonical parser-pass pipeline order in `AllParsePasses()`.
- Important symbols/configuration: ordered `Pass` construction, optional `extra_flags`, `import_paths`, and `debug`.
- Integration role: this file is the orchestration point; order matters heavily, e.g. imports before loop/macro passes, map sugar after C macro expansion, named params after map sugar, statement imports last.
- Risks/study notes: comments document subtle policy choices, especially external/internal import timing and why `ResolveStatementImports` must run after macro expansion.

## `sources/bpftrace/src/ast/passes/pid_filter_pass.cpp`
- Purpose: injects an AST-level `pid` guard into probes when attach-time pid filtering is unavailable for the probe type.
- Important symbols: `probe_needs_pid_filter()`, `create_pid_filter()`, `PidFilterPass`.
- Dependencies/integration: depends on `BPFtrace::pid()`, probe provider classification via `probetype()`, and AST synthesis of `if (pid != X) return`.
- Risks/study notes: comment notes AOT incompatibility because code may already be generated; the first attach point needing filtering wraps the whole probe block and short-circuits further checks.

## `sources/bpftrace/src/ast/passes/pid_filter_pass.h`
- Purpose: declares `CreatePidFilterPass()`.
- Integration role: factory-only header for the pid-injection pass.
- Study note: no exposed state; effect is purely AST mutation.

## `sources/bpftrace/src/ast/passes/portability_analyser.cpp`
- Purpose: rejects script constructs that current AOT mode cannot relocate or supply portably.
- Important symbols: `PortabilityAnalyser` visitor over `PositionalParameter`, `Builtin`, `Call`, `Cast`; `CreatePortabilityPass()`.
- Dependencies/integration: relies on diagnostics and an environment-variable side channel `__BPFTRACE_NOTIFY_AOT_PORTABILITY_DISABLED` for test infrastructure.
- Risks/study notes: blocked features are concrete and narrow here: positional params, `curtask`, `kaddr`/`__builtin_uaddr`/`cgroupid`, and struct casts; comments tie each restriction to missing runtime relocation support.

## `sources/bpftrace/src/ast/passes/portability_analyser.h`
- Purpose: declares `CreatePortabilityPass()`.
- Integration role: opt-in pass for AOT portability validation.
- Study note: behavior is intentionally centralized in the `.cpp`.

## `sources/bpftrace/src/ast/passes/printer.cpp`
- Purpose: pretty-printer/formatter for the AST, including comments/metadata preservation, width-aware layout, and debug-mode type annotations.
- Important symbols: internal `Buffer`, `Line`, `Text`, `Comment`, `Formatter` visit overloads for most AST node types, `is_primitive()`, `format_list()`, and `operator<<`.
- Dependencies/integration: consumes `MetadataIndex`, optional `TypeMap`, AST node APIs, and helpers like `typestr()`, `opstr()`, `util::rtrim`; supports `Minimal`, `Full`, and `Debug` output modes.
- Risks/study notes: formatting logic is semantic in places (e.g. compact ternary vs full `if`, attachpoint raw string preservation, skipping macros outside `Full` mode); width heuristics attempt aesthetic partitioning rather than deterministic minimal lines, so formatting changes may be nontrivial to reason about.

## `sources/bpftrace/src/ast/passes/printer.h`
- Purpose: declares the printer subsystem.
- Important symbols: `Buffer`, `FormatMode`, `Formatter`, `Printer`, default width `90`.
- Integration role: public interface for AST serialization/debug dumping.
- Study note: `Printer` reconstructs metadata from `ASTContext` per visit, while `Formatter` is the real recursive engine.

## `sources/bpftrace/src/ast/passes/probe_prune.cpp`
- Purpose: handles probes whose attach-point expansion produced no valid attach points.
- Important symbols/configuration: `CreateProbePrunePass()`, `ConfigMissingProbes` behavior (`error` vs `warn` vs prune).
- Dependencies/integration: uses `BPFtrace` config and `Program::clear_empty_probes()`.
- Risks/study notes: in non-error modes the pass mutates the program by removing empty probes, which can change script behavior; warning text calls that out explicitly.

## `sources/bpftrace/src/ast/passes/probe_prune.h`
- Purpose: declares `CreateProbePrunePass()`.
- Integration role: factory-only header.
- Study note: no public state.

## `sources/bpftrace/src/ast/passes/recursion_check.cpp`
- Purpose: detects dangerous `fentry`/`fexit` attachments to known recursive kernel locking functions and enables runtime mitigation.
- Important symbols: `RECURSIVE_KERNEL_FUNCS`, `is_recursive_func()`, `RecursionCheck`, `CreateRecursionCheckPass()`.
- Dependencies/integration: uses `ProbeMatcher`, `FunctionInfo`, and mutates `bpftrace_.need_recursion_check_`; logs a warning instead of rejecting the script.
- Risks/study notes: scope is deliberately narrow and string-based; only matched function names in this hard-coded set trigger mitigation, so safety coverage is conservative rather than comprehensive.

## `sources/bpftrace/src/ast/passes/recursion_check.h`
- Purpose: declares `CreateRecursionCheckPass()`.
- Integration role: factory-only header for recursion/deadlock mitigation detection.
- Study note: no state exported.

## `sources/bpftrace/src/ast/passes/resolve_imports.cpp`
- Purpose: resolves root imports, statement imports, recursive `.bt` imports, stdlib-on-demand imports, and non-`.bt` support objects/headers/C sources.
- Important symbols: `Imports::import_any()/import_stdlib()`, `ResolveRootImports`, `ResolveStdlibMacroImports`, `ResolveStatementImports`, `check_permissions()`, `import_bt_file()`, `import_script()`, `import_c()`, `import_object()`.
- Dependencies/integration: uses filesystem APIs, `PassManager` + parse pass for imported scripts, embedded `Stdlib`, macro-name-to-file mapping, and returns `Imports` state for later passes.
- Risks/study notes: imports from globally writable directories are refused or skipped; imported `.bt` scripts cannot contain non-empty `config`; stdlib override behavior is subtle (`import "stdlib"` from filesystem suppresses later embedded stdlib `.bt` conditional imports except `stdlib/internal.bt`).

## `sources/bpftrace/src/ast/passes/resolve_imports.h`
- Purpose: declares import-state containers and import APIs.
- Important symbols: `LoadedObject`, `ExternalObject`, `ScriptObject`, `Imports`, plus root/statement import pass factories.
- Integration role: central state passed between import-related passes and later consumers compiling C sources/objects/scripts.
- Study note: `LoadedObject` abstracts owned vs embedded data with `string_view`/`string` variant; `ExternalObject` keeps filesystem path for linker use.

## `sources/bpftrace/src/ast/passes/resource_analyser.cpp`
- Purpose: computes runtime resource requirements from typed AST usage: maps, scratch buffers, async event metadata, string/call stack/map key buffers, named params, and per-call formatting descriptors.
- Important symbols: `ResourceAnalyser`, `resources()`, `update_map_info()`, `maybe_allocate_map_key_buffer()`, `uses_usym_table()`, `exceeds_stack_limit()`.
- Dependencies/integration: consumes `MapMetadata`, `NamedParamInfo`, `TypeMap`, `BPFtrace` config/feature state, and writes final `b.resources`; heavily tied to async event structs and map/value typing.
- Risks/study notes: analysis intentionally over-allocates in some cases (e.g. variable tracking) for robustness; special handling exists for sugared map ops, histogram/tseries detail consistency, and iter-probe `printf`; stack-limit decisions are configuration-driven (`on_stack_limit`) and affect scratch-buffer allocation strategy.

## `sources/bpftrace/src/ast/passes/resource_analyser.h`
- Purpose: declares `CreateResourcePass()`.
- Integration role: factory-only header for resource collection.
- Study note: pass output is written into `BPFtrace`, not exposed as a typed state here.

## `sources/bpftrace/src/ast/passes/tracepoint_format_parser.cpp`
- Purpose: parses tracefs tracepoint `format` files into `Struct` metadata for `args`.
- Important symbols: `TracepointFormatFileError`, `TracepointFormatParser::parse_format_file()`, `parse_section()`, `parse_field()`, `get_tracepoint_struct()`.
- Dependencies/integration: uses tracefs path helpers, BTF type lookup (`btf_->get_stype`), and produces `Field`/`Struct` objects with kernel address-space tagging.
- Risks/study notes: requires BTF data; special-cases `__data_loc` as kernel `int64`; array parsing treats `char[N]` as string and other arrays as `CreateArray`; structure size is derived from the last field’s offset plus size, so parser assumes format-file ordering covers full record layout.

## `sources/bpftrace/src/ast/passes/tracepoint_format_parser.h`
- Purpose: declares tracepoint format parsing API and error type.
- Important symbols: `TracepointFormatFileError`, `TracepointFormatParser`.
- Integration role: reusable helper for argument/type resolution of tracepoint probes.
- Study note: parser exposes a protected stream-based `get_tracepoint_struct()` for tests/subclassing.

## `sources/bpftrace/src/ast/passes/types/ast_transformer.cpp`
- Purpose: performs post-type-resolution AST rewrites such as tuple index lowering, tuple/record comparison lowering, constant `sizeof`/`offsetof`/`typeinfo`, bool-cast folding, and implicit pointer dereference insertion for field access.
- Important symbols: `AstTransformer`, `RunAstTransformer()`, `try_tuple_cast()`, `try_record_cast()`, `expand_macro()` after rewrites.
- Dependencies/integration: consumes `ResolvedTypes`, `MacroRegistry`, and `fold_literals` helpers; intended as a typed normalization pass before later codegen.
- Risks/study notes: tuple/record equality becomes `memcmp`/`memcmp_record` plus bool cast/inversion; field access mutates AST by injecting repeated unary `*` based on pointee depth; macro expansion is re-run after each transformed expression, so transforms can expose latent macro calls.

## `sources/bpftrace/src/ast/passes/types/ast_transformer.h`
- Purpose: declares `RunAstTransformer()`.
- Integration role: bridge between type-resolution results and AST mutation.
- Study note: header only needs `ResolvedTypes` and forward-declared `MacroRegistry`.

## `sources/bpftrace/src/ast/passes/types/cast_creator.cpp`
- Purpose: inserts implicit casts required by resolved types for assignments, comparisons, calls, map keys/values, returns, ranges, tuples, and records.
- Important symbols: `try_tuple_cast()`, `try_record_cast()`, `try_expression_cast()`, `try_int_cast()`, `try_string_cast()`, `CastCreator`, `RunCastCreator()`.
- Dependencies/integration: uses `TypeMap`, `TypeMetadata`, parsed-type bridge, map-sugar helpers, BTF function prototypes, and `BPFtrace`; this is the main AST cast-injection stage before final type checking/codegen.
- Risks/study notes: integer narrowing may warn rather than fail for non-literals; tuple/record casts rebuild literals/accesses field-by-field to preserve evaluation order and structure shape; pointer compatibility for external functions is permissive in some cases; probe returns are forced to 64-bit integers.

## `sources/bpftrace/src/ast/passes/types/cast_creator.h`
- Purpose: declares tuple/record cast helpers and `RunCastCreator()`.
- Integration role: shared API for structural cast synthesis.
- Study note: exposing `try_tuple_cast`/`try_record_cast` lets other typed transforms reuse the same logic.

## `sources/bpftrace/src/ast/passes/types/parsed_type_bridge.cpp`
- Purpose: converts between parsed AST type syntax (`ParsedType`) and internal `SizedType`.
- Important symbols: `parsed_type_to_sized_type()`, `sized_type_to_parsed_type()`.
- Dependencies/integration: depends on builtin type lookup, array normalization, and AST node construction; used by cast creation and other typed rewrites.
- Risks/study notes: unresolved identifiers default to C struct types on parse->sized conversion; some rich type categories (string/buffer/inet) round-trip through identifier-plus-array syntax conventions.

## `sources/bpftrace/src/ast/passes/types/parsed_type_bridge.h`
- Purpose: declares the parsed-type/SizedType conversion helpers.
- Integration role: lightweight bridge header across AST and type-system code.
- Study note: keeps AST forward declarations minimal.

## `sources/bpftrace/src/ast/passes/types/pre_type_check.cpp`
- Purpose: runs early semantic validation that does not require full type inference: variable lifecycle checks, map-disallowed contexts, builtin arity/range checks, safe-mode restrictions, probe availability checks, and some literal-specific builtin validation.
- Important symbols: `VariablePreCheck`, `MapCheck`, `CallPreCheck`, `CALL_NARGS`, `CreatePreTypeCheckPass()`.
- Dependencies/integration: uses `BPFtrace` config/features, architecture register metadata, format-string-independent literal checks, and map-sugar helper sets; runs before full type checking.
- Risks/study notes: variable shadowing is disallowed, variables used before assignment only warn, and meta contexts (`sizeof`/`typeof`/`typeinfo`) suppress some assignment warnings; builtin-specific validation is extensive and centralized here, so later passes assume normalized nargs and literal invariants.

## `sources/bpftrace/src/ast/passes/types/pre_type_check.h`
- Purpose: declares `CreatePreTypeCheckPass()` and documents its three validation areas.
- Integration role: contract/header for early semantic checking.
- Study note: comments are useful roadmap for where to look before type inference.

## `sources/bpftrace/src/ast/passes/types/type_checker.cpp`
- Purpose: final AST type validation after type inference/cast insertion, including builtin arg types, map compatibility, control-flow constraints, cast legality, printable types, and unused map warnings.
- Important symbols: `TypeChecker`, `CALL_ARG_TYPE_SPEC`, `IsValidVarDeclType()`, `RunTypeChecker()`.
- Dependencies/integration: consumes `TypeMap`, `TypeMetadata`, `CDefinitions`, `BPFtrace` features/config, format-string parser, and BTF compatibility helpers; this is the main enforcement layer before codegen/resource use.
- Risks/study notes: builtin validation mixes generic arg-spec checks with deep per-function logic; loop context affects warnings (`print()` in loop) and legality (`ctx`-access builtins in `for`); map declaration compatibility is checked against inferred key/value types; non-void expression statements warn on discarded return values.

## `sources/bpftrace/src/ast/passes/types/type_checker.h`
- Purpose: declares `RunTypeChecker()`.
- Integration role: public entrypoint for final type validation.
- Study note: all substantive behavior is intentionally hidden in the implementation.
