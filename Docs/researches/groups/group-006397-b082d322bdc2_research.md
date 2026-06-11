## `sources/llvm-project/llvm/lib/TableGen/TGParser.cpp`
- Purpose: implements most of the TableGen parser and its semantic actions: scope lookup, template argument binding, record/multiclass inheritance, `foreach`/`if` lowering, `let` application, value parsing, and final record materialization into `RecordKeeper`.
- Important symbols/configuration: `checkConcrete`/`checkBitsConcrete` enforce resolved initializers; `QualifyName` and `QualifiedNameOfImplicitName` manage implicit `NAME` scoping; `TGVarScope::getVar` resolves locals, fields, template args, foreach iterators, and multiclass args; `SetValue` now supports `LetMode::{Replace,Append,Prepend}` with type-specific concatenation for list/string/dag; `resolve` executes deferred `ForeachLoop`/if-lowered loops with substitution stacks; `addDefOne` finalizes defs, assertions, dumps, defsets, and uniqueness checks.
- Dependencies: tightly coupled to `TGLexer`, `Record`/`RecordVal`/`Init` subclasses, `MapResolver`, `ArgumentInit`, `RecTy`, and error/reporting utilities from LLVM TableGen core.
- Integration role: this is the front end for `.td` parsing; it builds the in-memory record graph consumed by TableGen backends and target descriptions. It also owns syntax and semantics for bang operators, class/multiclass expansion, anonymous defs, defsets, `deftype`, `defvar`, `dump`, and assertions.
- Risks: semantics are spread across parse and post-parse resolution, so behavior depends on when `Final` resolution happens; `append`/`prepend` only work for list/string/dag and reject bit-slices; many paths depend on `TypedInit` casts and can fail late; top-level `dump` forces eager reference resolution with a dummy resolver; deferred loop/if lowering can make scope and type failures non-local.
- Study notes: trace `ParseObject` -> `ParseDef`/`ParseClass`/`ParseMultiClass`/`ParseDefm`; for value syntax, `ParseSimpleValue` + `ParseValue` suffix handling is the core; for multiclass expansion, follow `ParseDefm`, `resolveArgumentsOfMultiClass`, and `resolve`; for field mutation semantics, compare `ParseBodyItem`, `ParseLetList`, `ApplyLetStack`, and `SetValue`.

## `sources/llvm-project/llvm/lib/TableGen/TGParser.h`
- Purpose: declares parser-side data structures and the `TGParser` interface used to turn token streams into `RecordKeeper` state.
- Important symbols/configuration: `LetMode` and `LetModeAndName` model `let`, `let append`, and `let prepend`; `LetRecord` stores pending top-level/group let bindings; `RecordsEntry` is a tagged holder for `Record`, `ForeachLoop`, assertion, or dump; `ForeachLoop`, `DefsetRecord`, and `MultiClass` capture deferred parse products; `TGVarScope` models nested local/record/loop/multiclass scopes.
- Dependencies: includes `TGLexer.h`, `llvm/TableGen/Error.h`, and `llvm/TableGen/Record.h`; parser methods are built around `Init`, `RecTy`, `Record`, `RecordKeeper`, `ArgumentInit`, `MapResolver`, and source locations.
- Integration role: this header is the boundary between lexer/input management and parser/semantic logic. It exposes the parser entrypoint (`ParseFile`), scope push/pop helpers, and all private parse/semantic helpers used by `TGParser.cpp`.
- Risks: API shape shows substantial parser statefulness (`LetStack`, `Loops`, `CurMultiClass`, `CurScope`, `Defsets`), so correctness depends on matched push/pop and stack discipline; `ParseOptionalBitList` is declared here but not shown in this subset, so callers should not assume it is active based on this file alone.
- Study notes: the class layout cleanly separates semantic helpers from parser helpers; the `IDParseMode` enum is key to understanding when unresolved identifiers are legal during parsing.

## `sources/llvm-project/llvm/lib/TableGen/TGTimer.cpp`
- Purpose: implements phase/backend timing utilities for TableGen.
- Important symbols/configuration: `TGTimer::startTimer` stops any running timer before starting a new one; `BackendTimer` marks backend-phase timing specially; `stopBackendTimer` is a guarded no-op unless backend timing is active.
- Dependencies: depends on `llvm/TableGen/TGTimer.h` and LLVM `Timer`/timing-group types provided there.
- Integration role: gives TableGen drivers/backends a simple phase timing API where only one timer is active at a time.
- Risks: `stopTimer` asserts if called without a prior start; starting a new timer while a backend timer is running clears the old timer state, so misuse can silently change which interval is reported.
- Study notes: behavior is intentionally simple: timer start is also an implicit stop/switch operation.

## `sources/llvm-project/llvm/lib/TableGen/TableGenBackend.cpp`
- Purpose: provides backend registration/callback plumbing and a helper to emit standard generated-file headers.
- Important symbols/configuration: specialized `cl::OptionValue<FnT>` makes `function_ref`-like backend callbacks storable in `cl::opt`; `ManagedStatic<cl::opt<FnT>> CallbackFunction` holds the selected emitter; `Opt::Opt` registers literal command-line options; `ApplyCallback` dispatches either single-file or multi-file generators; `emitSourceFileHeader` formats an 80-column banner and includes source filename when available.
- Dependencies: uses LLVM command-line, `ManagedStatic`, path utilities, `raw_ostream`, and `TableGenBackend.h` types such as `FnT` and `TableGenOutputFiles`.
- Integration role: this is the generic backend-selection layer used by TableGen executables and emitters, plus the shared source-header generator many emitters call.
- Risks: only one callback slot is active, so default selection and literal option registration order matter; `printLine` asserts header width assumptions instead of recovering.
- Study notes: `ApplyCallback` is the minimal execution path worth following when studying how a `-gen-*` option reaches an emitter.

## `sources/llvm-project/llvm/lib/TableGen/TableGenBackendSkeleton.cpp`
- Purpose: example/skeleton TableGen backend showing both class-based and direct-function emitter registration styles.
- Important symbols/configuration: `SkeletonEmitter` stores `const RecordKeeper &` and emits only a generated-file header in `run`; `OptClass<SkeletonEmitter> X` registers a class-style backend under `gen-skeleton-class`; `Opt Y` registers a direct callback under `gen-skeleton-entry`.
- Dependencies: depends on `llvm/TableGen/TableGenBackend.h`, `RecordKeeper`, and `raw_ostream`.
- Integration role: serves as a minimal template for new TableGen backends and demonstrates the registration API declared in `TableGenBackend.cpp`.
- Risks: intentionally a stub; it suppresses unused warnings with `(void)Records`, so no record traversal or validation exists here.
- Study notes: useful as the shortest path for understanding backend wiring before reading real emitters.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64.h`
- Purpose: top-level AArch64 backend interface header declaring pass factory functions, pass initialization hooks, and new-pass-manager pass classes.
- Important symbols/configuration: declares legacy `FunctionPass`/`ModulePass` creators plus NPM `run(...)` pass types; several passes own rule-config objects via `std::unique_ptr` (`AArch64O0PreLegalizerCombinerPass`, `AArch64PreLegalizerCombinerPass`, `AArch64PostLegalizerLoweringPass`); `AArch64PostLegalizerLoweringPass::getRequiredProperties()` requires legalized machine IR; `AArch64SIMDInstrOptPass` keeps per-pass maps for optimization state.
- Dependencies: includes MC target desc/base info, machine-function analysis headers, pass infrastructure, target machine types, and standard containers.
- Integration role: this is the backend’s shared declaration hub used across target machine construction, pass registration, and pass pipeline assembly for AArch64.
- Risks: header mixes legacy and NPM APIs, so pipeline code must pick the correct entrypoints; many declarations rely on out-of-line definitions elsewhere, so this file is interface-heavy but not behavior-revealing by itself.
- Study notes: use this file as the index of AArch64 pass surface area; mapping a pass name here to its `.cpp` implementation is the fastest way to explore the backend.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64.td`
- Purpose: root TableGen target description for AArch64, assembling includes, target-wide definitions, unsupported-feature groupings, asm parser/writer variants, and the `Target` definition.
- Important symbols/configuration: includes feature, FMV, register, register-bank, calling convention, schedule, instruction, predicate, combine, processor, and perf-counter `.td` files; `defm : RemapAllTargetPseudoPointerOperands<GPR64sp>;` applies pseudo-pointer remapping; `AArch64Unsupported` and derived defs aggregate feature predicates for schedule models; `GenericAsmParserVariant` and `AppleAsmParserVariant` define tokenizer/break rules; `GenericAsmWriter` and `AppleAsmWriter` configure MC asm writers; `def AArch64 : Target` binds instruction set, parser variants, writers, and register renaming support.
- Dependencies: depends on many included AArch64 `.td` fragments plus target-independent `llvm/Target/Target.td`.
- Integration role: this is the central TableGen composition point for the AArch64 target; generated register/instruction/scheduling/parser/printer artifacts flow from this graph.
- Risks: feature-negation groups such as `SVEUnsupported`/`SMEUnsupported` are cumulative via `!listconcat`, so ordering and maintenance errors can affect scheduling model gating broadly; behavior lives mostly in included files, not locally.
- Study notes: read this first to understand the target’s TableGen topology, then dive into the included fragments relevant to registers, instructions, or schedules.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64A53Fix835769.cpp`
- Purpose: machine-function pass implementing the Cortex-A53 erratum 835769 workaround by inserting `NOP`s between certain memory/prefetch instructions and following 64-bit integer multiply-accumulate instructions.
- Important symbols/configuration: `isFirstInstructionInSequence` recognizes loads/stores/prefetches; `isSecondInstructionInSequence` recognizes affected multiply-accumulates and excludes `Ra = XZR`; `getBBFallenThrough`/`getLastNonPseudo` allow pattern detection across fallthrough basic blocks; `insertNopBeforeInstruction` inserts in the current block or previous fallthrough block; both legacy and NPM pass entrypoints preserve CFG analyses.
- Dependencies: uses AArch64 opcodes from generated headers, `AArch64Subtarget` feature query `fixCortexA53_835769()`, machine IR utilities, and LLVM pass/statistics/debug infrastructure.
- Integration role: target-specific post-RA workaround pass, guarded by subtarget configuration.
- Risks: correctness depends on `analyzeBranch` accurately identifying fallthrough predecessors; only non-pseudo instructions participate, so pseudo expansion timing matters; pattern matching is intentionally narrow and opcode-based.
- Study notes: the actual transform is simple; most subtlety is in cross-block predecessor/fallthrough handling and in deferring insertions until after scanning.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64A57FPLoadBalancing.cpp`
- Purpose: machine-function pass for Cortex-A57 that re-colors FP multiply / multiply-accumulate chains onto odd/even scalar FP registers to balance execution-unit usage.
- Important symbols/configuration: hidden CLI knobs `TransformAll` and `OverrideBalance` alter behavior for testing; `Chain` models linked MUL/MLA sequences with start/last/kill markers, preferred parity, and fixup requirements; `scanInstruction` builds active chains from `FMUL*`/`FMA*`-family opcodes; `EquivalenceClasses<Chain*>` groups overlapping chains; `colorChainSet` greedily assigns parity based on chain size, fixup cost, and running block parity; `scavengeRegister` uses `LiveRegUnits` and `RegisterClassInfo` to find an available even/odd register; `colorChain` rewrites defs/uses through substitution maps.
- Dependencies: relies on AArch64 instruction encodings/opcodes, `AArch64Subtarget::balanceFPOps()`, machine register info, register scavenging/liveness utilities, and pass/debug infrastructure.
- Integration role: target-specific scheduling/register-rewrite optimization after register allocation, attempting to improve FP throughput without changing CFG.
- Risks: algorithm intentionally approximates interference and ignores some dependency structure; it only chains MLAs when the accumulator operand is marked `kill`; recoloring is abandoned if no suitable scavenged register exists; chains requiring end fixups are conservatively kept in preferred color.
- Study notes: this file is algorithm-heavy; understand it in phases: chain discovery, overlap grouping, parity decision, then physical-register rewrite.

## `sources/llvm-project/llvm/lib/Target/AArch64/AArch64AdvSIMDScalarPass.cpp`
- Purpose: machine-function pass that rewrites selected GPR-based 64-bit scalar ops to AdvSIMD scalar equivalents when that should reduce or not increase GPR/FPR cross-class copies.
- Important symbols/configuration: hidden `TransformAll` forces conversion for testing; `STATISTIC`s track scalarized instructions and copy churn; `getTransformOpcode` currently maps a small opcode set (`ADDXrr`, `SUBXrr`, `ANDXrr`, `EORXrr`, `ORRXrr`) to SIMD scalar forms; `getSrcFromCopy` recognizes cross-class copy patterns (`FMOV*`, `UMOVvi64`, `COPY` with FPR/GPR classes); `isProfitableToTransform` estimates removable vs new copies using local SSA use/def inspection; `transformInstruction` reuses original FPR sources when possible, inserts FPR64 virtuals/copies otherwise, emits the SIMD opcode, then copies result back to GPR.
- Dependencies: depends on AArch64 opcode/register-class definitions, `AArch64InstrInfo`, `AArch64RegisterInfo`, machine SSA/register info, and pass/statistics/debug support.
- Integration role: a local machine-IR profitability transform that trades instruction class for fewer cross-bank copies, without CFG changes.
- Risks: heuristic is intentionally local and approximate, not graph/global-cost based; it assumes SSA single-def properties when inspecting defining instructions; destination still gets copied back to GPR in the general case, so benefits depend on neighboring copy/transform opportunities.
- Study notes: the best reading path is `isTransformable` -> `isProfitableToTransform` -> `transformInstruction`; the long header comment explains the more ambitious graph-based approach that is not yet implemented.
