## `sources/llvm-project/llvm/include/llvm/TableGen/Record.h`
- Purpose: core TableGen object model. It defines the type system (`RecTy` hierarchy), value/AST nodes (`Init` hierarchy), high-level record containers (`RecordVal`, `Record`, `RecordKeeper`), and reference-resolution machinery (`Resolver` subclasses).
- Important symbols:
  - `RecTy` subclasses model TableGen types: `BitRecTy`, `BitsRecTy`, `IntRecTy`, `StringRecTy`, `ListRecTy`, `DagRecTy`, `RecordRecTy`.
  - `Init`/`TypedInit` subclasses model literals, references, operators, DAGs, lists, anonymous defs, field references, etc. Notable families: `BitInit`, `BitsInit`, `IntInit`, `StringInit`, `ListInit`, `DagInit`, `VarInit`, `DefInit`, `FieldInit`, plus operator nodes `UnOpInit`, `BinOpInit`, `TernOpInit`, `CondOpInit`, `FoldOpInit`, `IsAOpInit`, `ExistsOpInit`, `InstancesOpInit`.
  - `RecordVal` stores field metadata: name, type, value, source location, field kind (`FK_Normal`, `FK_NonconcreteOK`, `FK_TemplateArg`), use tracking, reference locations.
  - `Record` represents defs/classes/multiclasses, including inheritance, template args, assertions/dumps, late reference resolution, typed field accessors, and unique IDs.
  - `RecordKeeper` owns all classes/defs/globals, uniqueness state, lookup caches, timers, and derived-definition queries.
- Dependencies/configuration: heavily uses LLVM ADT support (`FoldingSet`, `DenseMap`, `SmallVector`, `TrailingObjects`, `PointerIntPair`, `StringRef`, `SMLoc`) to intern nodes and store variable-sized AST objects efficiently.
- Integration role: this is the central ABI for TableGen parsing, semantic analysis, backend emission, and any utility inspecting `.td` records. `SearchableTable`, `SetTheory`, and backend emitters all depend on these abstractions.
- Risks:
  - Many nodes rely on uniquing and pointer identity; misuse can break caching assumptions.
  - Several classes use `TrailingObjects` and custom delete; sized-delete or incorrect construction would be unsafe.
  - `resolveReferences`/`Fold` behavior is intentionally staged; calling too early vs final resolve changes diagnostics and concreteness.
  - `Record` forbids diamond inheritance by assertion; backends relying on class graphs should not assume arbitrary DAGs.
- Study notes: understand `RecTy`/`Init` first, then `Record`/`RecordKeeper`, then the resolver classes. The `getValueAs*` helpers on `Record` are the main backend-facing convenience API.

## `sources/llvm-project/llvm/include/llvm/TableGen/SearchableTable.td`
- Purpose: declarative schema for generating searchable enums/tables from TableGen records.
- Important symbols:
  - `GenericEnum`: defines a generated C++ enum from all records deriving from `FilterClass`; optional `NameField`, `ValueField`, `UnderlyingType`.
  - `GenericTable`: defines a generated C++ array/table from records deriving from `FilterClass`; configurable `Fields`, optional `PrimaryKey`, `PrimaryKeyName`, `PrimaryKeyEarlyOut`, `PrimaryKeyReturnRange`, and optional record-level filter via `FilterClassField`.
  - `SearchIndex`: defines secondary lookup indices over a `GenericTable`, with `Key` and optional `EarlyOut`.
  - `SearchableTable`: legacy combined table/enum form.
- Dependencies/configuration: pure `.td` schema, no implementation here. It assumes a backend exists that interprets fields like `TypeOf_<Field>` to disambiguate emitted C++ types.
- Integration role: consumed by a TableGen backend to emit binary-search-friendly static data structures and lookup APIs, typically for target metadata tables.
- Risks:
  - `Fields` typing is partly inferred and partly string-driven (`TypeOf_xxx`), so schema mistakes become generator or emitted-C++ errors.
  - `EarlyOut` is only valid when the first key field is integral; the contract is documented but not enforced here.
  - `PrimaryKeyReturnRange` changes lookup ABI shape and must match consumer expectations.
- Study notes: this file is declarative only; the real behavior lives in the corresponding backend emitter. When reading generated code, map emitted enum/table/search functions back to these record fields.

## `sources/llvm-project/llvm/include/llvm/TableGen/SetTheory.h`
- Purpose: evaluates DAG expressions into ordered sets of `Record*`, with support for both built-in set operators and target-specific set expanders.
- Important symbols:
  - `SetTheory::RecSet` is `SmallSetVector<const Record *, 16>`, preserving insertion order while deduplicating.
  - `Operator` is the pluggable DAG-op interface; `apply` mutates a result set.
  - `Expander` is the pluggable named-set expansion interface for records representing sets.
  - `Expansions` memoizes expanded record sets; `Operators` and `Expanders` are name-indexed registries.
  - Public API: `addExpander`, `addFieldExpander`, `addOperator`, `evaluate`, `expand`.
- Dependencies/configuration: depends on `Init`, `DagInit`, `Record`, `SMLoc`, and LLVM container types (`SetVector`, `StringMap`).
- Integration role: used by TableGen backends that need to interpret `.td` DAGs as ordered record sets, especially instruction/register set descriptions.
- Risks:
  - Ordering matters because `RecSet` is ordered; changing evaluation order can change output even when the mathematical set is identical.
  - Expansion is memoized by `Record*`; mutable records or late resolution would interact poorly if used after caching.
  - Error handling and operator semantics are not visible here; consumers must inspect implementation for diagnostics and recursion behavior.
- Study notes: distinguish two concepts: “operator evaluation” for DAG syntax and “record expansion” for named sets. `addFieldExpander` is the convenience path for classes whose set contents live in one field.

## `sources/llvm-project/llvm/include/llvm/TableGen/SetTheory.td`
- Purpose: forward declarations for standard DAG operator names used by set-theory evaluation in TableGen source.
- Important symbols: `def add`, `sub`, `and`, `shl`, `rotl`, `rotr`, `sequence`, `decimate`, `interleave`; `trunc` is intentionally omitted due to a name collision.
- Dependencies/configuration: pure declaration file; intended to be included by target `.td` files so operator names exist as records.
- Integration role: bridges textual DAG operator spelling in `.td` files with the C++ `SetTheory` operator registry.
- Risks:
  - The file itself notes inconsistent usage across the tree.
  - The `trunc` omission means consumers must know alternative declarations or avoid that spelling.
- Study notes: this is metadata, not implementation. Its main value is documenting the operator vocabulary expected by `SetTheory`.

## `sources/llvm-project/llvm/include/llvm/TableGen/StringMatcher.h`
- Purpose: emits generated C++ code that classifies an input string using a switch/tree structure.
- Important symbols:
  - `StringMatcher::StringPair` is `(match-string, emitted-code)`.
  - Constructor captures the inspected variable name, the match table, and output stream.
  - `Emit` is the public codegen entry point; `IgnoreDuplicates` indicates duplicate-handling policy.
  - `EmitStringMatcherForChar` is the recursive/private builder for per-character dispatch.
- Dependencies/configuration: uses `StringRef`, `ArrayRef`, `raw_ostream`, and STL strings/pairs only; this is a lightweight backend utility.
- Integration role: reused by TableGen emitters that need efficient generated parsers/lookup functions without handwritten decision trees.
- Risks:
  - The contract says emitted match code must not fall through; misuse by callers can generate invalid control flow.
  - Duplicate handling is caller-controlled; `IgnoreDuplicates` can mask ambiguous match tables.
  - Behavior/performance depends on the matching set shape, but implementation details are not visible here.
- Study notes: think of this as code-generation infrastructure, not a runtime matcher. The output is source code specialized to a known string set.

## `sources/llvm-project/llvm/include/llvm/TableGen/StringToOffsetTable.h`
- Purpose: interns strings into one concatenated blob and tracks per-string offsets for compact generated tables.
- Important symbols:
  - `StringOffset` maps unique strings to offsets.
  - `AggregateString` stores the combined string data.
  - Constructor options:
    - `AppendZero`: append NUL terminators between strings.
    - `ClassPrefix`: qualify emitted symbol names for static class members.
    - `UsePrefixForStorageMember`: control whether storage symbol emission uses the prefix.
  - APIs: `GetOrAddStringOffset`, `GetStringOffset`, `EmitStringTableDef`, `EmitString`.
- Dependencies/configuration: uses `StringMap`, `SmallString`, `StringExtras`, `std::optional`; emission relies on `raw_ostream`/`Twine` even though only declaration is shown.
- Integration role: common TableGen backend utility for compact string storage in generated C++ tables, reducing duplication and enabling offset-based references.
- Risks:
  - Offsets are layout-sensitive; changing `AppendZero` or emission strategy changes ABI of generated tables.
  - Empty string is forced to offset 0, which consumers may implicitly depend on.
  - MSVC-specific large-table fallback is documented; consumers should not assume emitted storage is always string-literal form.
- Study notes: important distinction between dedup/interning time and emission time. The table is optimized for generated static data, not dynamic lookup performance.

## `sources/llvm-project/llvm/include/llvm/TableGen/TGTimer.h`
- Purpose: thin wrapper around LLVM timers for TableGen phase/backend timing.
- Important symbols:
  - State: `TimingGroup`, `LastTimer`, `BackendTimer`.
  - `startPhaseTiming` creates a `"TableGen"` timer group.
  - `startTimer`/`stopTimer` manage per-phase timing and auto-stop previous timers.
  - `startBackendTimer`/`stopBackendTimer` reserve a special overall backend timer.
  - `stopPhaseTiming` destroys the timer group, which triggers report printing through LLVM timer machinery.
- Dependencies/configuration: built on `llvm::Timer`/`TimerGroup`; lifetime is RAII via `unique_ptr`.
- Integration role: attached to `RecordKeeper` and available to backends for phase instrumentation, especially when `--time-phases` is enabled.
- Risks:
  - Timer semantics depend on call order; starting backend timers and phase timers in the wrong order can suppress or replace prior timing.
  - No explicit thread-safety or nesting model is visible.
- Study notes: very small API. The main thing to trace is who owns it (`RecordKeeper`) and where backends call it.

## `sources/llvm-project/llvm/include/llvm/TableGen/TableGenBackend.h`
- Purpose: shared backend-registration and output utilities for TableGen emitters.
- Important symbols:
  - `TableGen::Emitter::FnT` is a tagged callback holder for either single-file or multi-file generators.
  - `Opt` registers a command-line backend option with a callback and description; `ByDefault` marks the fallback backend.
  - `OptClass<EmitterC>` adapts an emitter with `EmitterC(RK).run(OS)` into a registered option returning one output file.
  - `MultiFileOptClass<EmitterC>` adapts emitters that return `TableGenOutputFiles`.
  - `ApplyCallback` dispatches whichever registered backend option was selected.
  - `emitSourceFileHeader` writes standard LLVM-style generated-file headers.
- Dependencies/configuration: depends on `Main.h` for `TableGenOutputFiles`, plus `Record.h` and stream utilities.
- Integration role: this is the extension point for adding new `llvm-tblgen` backends and a convenience layer for standard emitter patterns.
- Risks:
  - `FnT` can hold either callback flavor; consumers must populate the correct arm.
  - `OptClass` materializes output through `raw_string_ostream`, so large outputs accumulate in memory before returning.
  - The comment notes single or multiple outputs; backend authors must match option behavior with driver expectations.
- Study notes: this file is about backend wiring, not record semantics. Start here when tracing how a `-gen-*` option hooks into an emitter implementation.

## `sources/llvm-project/llvm/include/llvm/Target/CGPassBuilderOption.h`
- Purpose: collects command-line-driven codegen pipeline options into one struct consumed by pass builder/configuration code.
- Important symbols:
  - `RunOutliner` and `RegAllocType` enums represent user-selectable codegen strategies.
  - `RegAllocTypeParser` extends LLVM command-line parsing with string literals like `default`, `pbqp`, `fast`, `basic`, `greedy`.
  - `CGPassBuilderOption` is the aggregate settings struct, mixing tri-state `std::optional<bool>` toggles with hard booleans and enum/string fields.
  - `getCGPassBuilderOption()` returns the populated settings snapshot.
- Dependencies/configuration: depends on `CommandLine.h`, `TargetOptions.h`, and `GlobalISelAbortMode`.
- Integration role: this is a configuration handoff layer between command-line parsing and codegen pass pipeline construction.
- Risks:
  - Many fields are optional tri-state rather than bool, so callers must distinguish “unset” from explicit false.
  - The comment says options are “not one-on-one but mostly corresponding” to `TargetPassConfig.cpp`; consumers should not assume exact parity.
  - Defaults are policy-significant, e.g. `DisableSelectOptimize = true`, `EnableTailMerge = true`.
- Study notes: read this alongside the pass-builder implementation. The struct shape reveals which codegen controls are intended to be externally tunable.

## `sources/llvm-project/llvm/include/llvm/Target/CodeGenCWrappers.h`
- Purpose: inline conversion helpers between C API enums (`llvm-c/TargetMachine.h`) and C++ codegen enums (`llvm/Support/CodeGen.h`).
- Important symbols:
  - `unwrap(LLVMCodeModel Model, bool &JIT)` converts a C API code model to `std::optional<CodeModel::Model>`, with `JIT` side-channel output for `LLVMCodeModelJITDefault`.
  - `wrap(CodeModel::Model Model)` converts the C++ enum back to the C API enum.
- Dependencies/configuration: depends on LLVM C API headers plus `CodeGen.h`; uses `std::optional` and `llvm_unreachable`.
- Integration role: keeps C bindings decoupled from broader target config includes while preserving translation logic near codegen enums.
- Risks:
  - `unwrap` returns `std::nullopt` for both default cases, with `JIT` carrying extra meaning; callers must inspect both outputs.
  - The fallback `return CodeModel::Small;` after the switch is only defensive; invalid C enum values are not diagnosed here.
  - `wrap` assumes exhaustive valid input and traps on unknown values.
- Study notes: tiny but ABI-relevant. This is the boundary logic used by C consumers of LLVM target-machine configuration.

## `sources/llvm-project/llvm/include/llvm/Target/GenericOpcodes.td`
- Purpose: canonical TableGen declaration set for GlobalISel generic machine opcodes that exist before target-specific instruction selection.
- Important symbols/configuration:
  - Base classes:
    - `GenericInstruction : StandardPseudoInstruction` sets `isPreISelOpcode = true` and optional `variadicOpsType`.
    - `ConstrainedInstruction<baseInst>` clones operand structure/commutability and marks FP-environment side effects.
  - Common fields across defs: `OutOperandList`, `InOperandList`, `hasSideEffects`, `mayLoad`, `mayStore`, `isCommutable`, `GISelMatchGenericTypes`, `isBranch`, `isTerminator`, `isBarrier`, `isIndirectBranch`, `isConvergent`.
  - Operand typing conventions are encoded in names like `type0`, `type1`, `ptype0`, `unknown`, `i32imm`, `untyped_imm_0`, `variable_ops`.
  - The file covers large opcode families: scalar integer ops, overflow/saturating/fixed-point ops, FP ops, strict FP variants, memory and atomic ops, vector construction/manipulation/reduction, intrinsics, branches, register access, memory intrinsics, traps, and optimization hints.
- Dependencies/configuration: pure `.td` declarations, but tightly coupled to TableGen instruction schemas such as `StandardPseudoInstruction`, operand classes, and GlobalISel matcher/type-inference logic.
- Integration role: this is foundational target-independent opcode metadata. Generated enums/descriptors from this file are consumed throughout GlobalISel, MIR parsing/printing, legalization, combining, and target lowering.
- Risks:
  - Flags are semantically significant; a wrong `mayLoad`/`mayStore`/`hasSideEffects`/`isConvergent` bit causes optimizer and scheduler miscompiles.
  - `GISelMatchGenericTypes = 1` affects pattern/type matching; missing or extra uses can break instruction selection.
  - Some comments encode nontrivial semantic contracts not enforced by the schema, e.g. `G_SEXT_INREG` immediate meaning, `G_INDEXED_*` addressing mode behavior, or `G_LOAD`/`G_STORE` expectations about `MachineMemOperand`.
  - These opcodes are documented as pre-ISel only; any surviving target-independent op late in the pipeline is usually a bug.
- Study notes: read by opcode family, not linearly. Start with `GenericInstruction`, then memory/branch flags, then strict-FP and variadic conventions, because those cross-cut most consumers.
