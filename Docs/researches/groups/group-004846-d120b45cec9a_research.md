## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/DataflowEnvironment.cpp`
- Purpose: implements `Environment`, the core mutable state for flow-sensitive analyses over CFGs: declaration/expression storage locations, values, flow conditions, call stack state, and record-prvalue result-object tracking.
- Important symbols: `intersectDeclToLoc`, `joinExprMaps`, `compareDistinctValues`, `joinDistinctValues`, `widenDistinctValues`, `joinLocToVal`, `widenKeyToValueMap`; `ResultObjectVisitor`; `Environment::{initialize, pushCall, popCall, join, widen, createValue, createObjectInternal, assume, proves, buildResultObjectMap}`.
- Configuration/limits: hardcoded `MaxCompositeValueDepth = 3` and `MaxCompositeValueSize = 1000` cap recursive record/value materialization; `equateUnknownValues()` intentionally treats unknown integer/pointer relations as equal to help convergence, explicitly marked unsound.
- Dependencies: tightly coupled to `DataflowAnalysisContext` for stable storage, flow-condition tokens, atom arena, modeled/synthetic fields; depends on AST node kinds, `Value` hierarchy, and `RecordStorageLocation`.
- Integration role: this is the shared execution substrate used by transfer functions and models. It initializes parameters/globals/`this`, preserves/intersects state across joins, widens loops, and maps record prvalues to concrete result objects so models can reason about constructors, temporaries, and returns.
- Risks/study notes: many asserts encode representation invariants; release-mode fallbacks exist in a few places (`getResultObjectLocation`). Join/widen logic has known precision/soundness compromises around booleans-in-integers, pointers/references, and unknown-value equivalence. Result-object propagation is AST-shape-sensitive and worth tracing when debugging record temporaries.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/DebugSupport.cpp`
- Purpose: provides readable debug formatting for flow-sensitive runtime types, mainly `Value::Kind` and SAT solver results.
- Important symbols: `debugString(Value::Kind)`, `debugString(Solver::Result::Status)`, `operator<<(raw_ostream&, Solver::Result::Assignment)`, `operator<<(raw_ostream&, const Solver::Result&)`.
- Dependencies: depends on `Solver`, `Value`, and LLVM stream/sort support.
- Integration role: used by debugging/logging paths to print stable symbolic names instead of raw enums; solver output is sorted by atom before printing.
- Risks/study notes: intentionally small surface area, but switches are exhaustive and guarded by `llvm_unreachable`; adding new `Value::Kind` or solver statuses requires updating this file.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Formula.cpp`
- Purpose: implements allocation and textual printing for logical `Formula` nodes used in flow conditions and boolean reasoning.
- Important symbols: `Formula::create`, local `sigil`, `Formula::print`.
- Dependencies: uses `llvm::BumpPtrAllocator` for arena-style trailing-object allocation and `AtomNames` for optional symbolic atom labels.
- Integration role: low-level representation support for the solver/arena stack; formulas are stored compactly with operands placed immediately after the object.
- Risks/study notes: `create()` assumes `numOperands(K)` matches the provided operands and that `Value` and operands are mutually exclusive. `print()` only handles arities 0/1/2, so any future n-ary formula form would require representation and printer changes.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/FormulaSerialization.cpp`
- Purpose: serializes/deserializes `Formula` trees to a compact prefix format without recursion.
- Important symbols: `compactSigil`, `serializeFormula`, `Operation`, `parseFormulaInternal`, `parseFormula`.
- Format details: terminals are `T`, `F`, and `V<atom-id>`; operators are single-character prefixes `! & | > =`. Parsing reuses an external `AtomMap` so repeated serialized atom IDs map to stable `Atom`s in the target `Arena`.
- Dependencies: depends on `Arena`, `Formula`, LLVM `Expected`/error helpers, and iterative stacks.
- Integration role: useful for persistence, testing, or debug transport of formulas while avoiding deep-recursion crashes on large expressions.
- Risks/study notes: `parseFormula()` appears to compute leftover suffix length as `Str.size() - OriginalSize`, which is likely reversed and could underflow or report nonsense. Parser only expects unary/binary operations and rejects unknown prefix bytes.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.cpp`
- Purpose: implements a self-contained HTML logger for visualizing CFG traversal, per-point analysis state, and value/storage models.
- Important symbols: `ModelDumper`, `HTMLLogger` class, `recordState`, `writeCode`, `writeCFG`, `buildCFGDot`, `renderSVG`, `Logger::html`.
- Dependencies: uses `AdornedCFG`, `Logger`, `TypeErasedDataflowAnalysis`, `Environment`, JSON support, embedded assets from `HTMLLogger.inc`, and external Graphviz `dot`.
- Integration role: captures block iterations, convergence markers, per-element state dumps, source-to-CFG token overlays, and built-in lattice dumps into an HTML+JSON bundle for postmortem analysis.
- Risks/study notes: `recordState()` only surfaces the immediately preceding expression’s built-in model, so it is intentionally partial. `writeCode()` relies on source ranges and raw encoding arithmetic, which is fragile around macros/range normalization. `renderSVG()` shells out to `dot`, so availability and subprocess errors directly affect output.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.css`
- Purpose: stylesheet for the HTML logger UI: timeline, CFG, source code overlay, and recursive value inspector.
- Important selectors/config: `#timeline`, `#bb-elements`, `#iterations`, `code.line`, `.bb.bb-select`, `.value`, `.property`; uses line-number pseudo-elements and selection/hover classes applied by JS.
- Dependencies: tightly coupled to IDs/classes emitted by `HTMLLogger.cpp` and the template/selection conventions in `HTMLLogger.html`/`.js`.
- Integration role: provides the visual state changes for block/element/iteration selection and hover, plus collapsible structured value displays.
- Risks/study notes: there is a stray semicolon after the `#bb-elements td:nth-child(1)` rule block (`};`), which is invalid CSS though usually tolerated. Styling assumes modern selector support such as `:has()`.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.html`
- Purpose: static HTML shell plus templates for the interactive analysis report.
- Important structure: `<template id="value-template">` for recursive value rendering; sections for `timeline`, `function`, `block`, and `element`; `<script>` bootstraps `HTMLLoggerData`, color generation, selection watching, and template copying.
- Dependencies: consumes JSON schema produced by `HTMLLogger.cpp`, styling from `HTMLLogger.css`, and the template/selection engine in `HTMLLogger.js`.
- Integration role: declarative view layer. Templates are re-inflated based on active selections, allowing the logger to ship one self-contained file instead of a web app plus backend.
- Risks/study notes: rendering assumes specific keys like `states`, `cfg`, `timeline`, `selection.*`, and recursive `v` objects. Any producer/consumer schema drift will break the UI silently.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/HTMLLogger.js`
- Purpose: client-side template engine and selection manager for the HTML logger.
- Important symbols: global `selection`, `updateSelection`, `updateSection`, `inflate`, `reinflate`, `mouseEventHandler`, `watchSelection`, `applyClassIf`, `classSelector`, `addBBColors`.
- Dependencies: operates on the DOM emitted by `HTMLLogger.html`; expects `HTMLLoggerData` JSON from `HTMLLogger.cpp`.
- Integration role: drives all interactivity: click/hover selection, conditional section visibility, template expansion with `data-for`/`data-if`/`data-let`/`data-use`, and per-basic-block coloring.
- Risks/study notes: template expressions are executed via `eval('with (data) {...}')`, explicitly trusting static templates but still making this unsuitable for untrusted content. `lastIter` uses ``${data.cfg[bb].iters}``, which stringifies the full array rather than the last iteration number; that looks like a logic bug for iteration selection defaults.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Logger.cpp`
- Purpose: provides logger implementations: a singleton null logger and a textual logger for streaming analysis progress/state.
- Important symbols: `Logger::null`, `TextualLogger`, `Logger::textual`; `beginAnalysis`, `enterBlock`, `enterElement`, `recordState`, `blockConverged`.
- Dependencies: `AdornedCFG`, `TypeErasedDataflowAnalysis`, LLVM color utilities, CFG printing, and `Environment::dump`.
- Integration role: lightweight runtime observability for dataflow execution without the HTML pipeline.
- Risks/study notes: `endAnalysis()` writes the summary to `llvm::errs()` instead of the logger’s `OS`, which is surprising and can split output streams. The dump is explicitly noted as verbose and omits user lattice details.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/CMakeLists.txt`
- Purpose: declares the `clangAnalysisFlowSensitiveModels` library build target.
- Important configuration: compiles `ChromiumCheckModel.cpp`, `UncheckedOptionalAccessModel.cpp`, and `UncheckedStatusOrAccessModel.cpp`; links against `clangAnalysis`, `clangAnalysisFlowSensitive`, `clangAST`, `clangASTMatchers`, and `clangBasic`.
- Dependencies: explicit library-level dependency on AST matchers and flow-sensitive analysis infrastructure.
- Integration role: build glue exposing the model implementations as a separate clang library component.
- Risks/study notes: if additional models are added, this file must be updated; link surface suggests these models are matcher-heavy and not purely core-analysis code.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/ChromiumCheckModel.cpp`
- Purpose: models Chromium `CHECK` machinery by marking control-flow paths that execute a check-failure helper as unreachable.
- Important symbols: `isCheckLikeMethod`, `ChromiumCheckModel::transfer`, cached `CheckDecls`.
- Dependencies: AST inspection of `CXXMethodDecl`, `NamespaceDecl`, `CallExpr`; uses `Environment::assume(false)` as the effect.
- Integration role: a narrow domain model that prunes impossible paths after fatal logging/check helpers, improving downstream reasoning.
- Risks/study notes: detection is name/namespace/class-shape based (`logging::CheckError::*Check` static methods). It is intentionally heuristic and tightly coupled to Chromium implementation details.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/UncheckedOptionalAccessModel.cpp`
- Purpose: models optional-like APIs and diagnoses unwraps (`value`, `*`, `->`) not proven safe by dataflow facts.
- Important symbols: extensive AST matchers for supported optional families (`std`, `absl`, `base`, `folly`, Bloomberg types); helpers like `getHasValue`, `setHasValue`, `transferUnwrapCall`, `transferValueOrImpl`, `handleConstMemberCall`, `transferSwap`, `evaluateEquality`; `buildTransferMatchSwitch`, `buildDiagnoseMatchSwitch`.
- Dependencies: heavy use of AST matchers, CFG match switch, `Environment`, `RecordOps`, smart-pointer accessor caching, synthetic fields, and boolean formulas. Synthetic fields introduced in the constructor are `"value"` and `"has_value"` for optionals, plus `"success"` for `testing::AssertionResult`.
- Integration role: this is both a transfer model and diagnoser. It tracks optional engagement, propagates it through construction/assignment/comparison/accessor patterns, and reports source ranges for unsafe unwraps.
- Risks/study notes: precision relies on many targeted heuristics and library spellings. Comments call out AST limitations, bool/integer modeling quirks, and matcher efficiency concerns. Const/non-const member caching invalidation is critical to avoid stale value flow. Good study path: start from `buildTransferMatchSwitch()` and map each matcher to the helper that mutates `"has_value"`.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/Models/UncheckedStatusOrAccessModel.cpp`
- Purpose: models `absl::Status`, `absl::StatusOr`, related logging/gtest adapters, and diagnoses unchecked `StatusOr` unwraps.
- Important symbols: namespace/type recognition helpers (`isStatusOrType`, `statusOrClass`, `findStatusType`), synthetic-field accessors (`locForStatus`, `locForOk`, `locForOkPredicate`, `locForOkMatcher`), transfer helpers for `ok()`, `status()`, comparisons, constructors, `emplace`, logging adapters, matcher adapters, and smart-pointer-like accessors; `buildTransferMatchSwitch`, `buildDiagnoseMatchSwitch`.
- Dependencies: same core flow-sensitive infrastructure as the optional model, plus matcher-heavy modeling of absl logging and gtest status matchers. Synthetic fields cover `StatusOr` (`status`, `value`), `Status`/derived (`ok`), `AssertionResult` (`ok`), `PredicateFormatterFromMatcher` (`ok_predicate`), and status matcher objects (`ok_matcher`).
- Integration role: domain model for propagating “OK-ness” through status/statusor APIs and surrounding helper ecosystems so the diagnoser can prove or flag unwrap safety.
- Risks/study notes: equality modeling is intentionally partial because only the `ok` bit is tracked, not full status codes or payload values. `findStatusType()` linearly scans `ASTContext` types. The model mixes transfer for direct APIs, pointer casts, and framework helpers; following `buildTransferMatchSwitch()` is the best entry point.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/RecordOps.cpp`
- Purpose: implements record copy/equality utilities over modeled fields and synthetic fields.
- Important symbols: `copyField`, `copySyntheticField`, `copyRecord`, `recordsEqual`.
- Dependencies: `Environment`, `DataflowAnalysisContext` modeled/synthetic field metadata, `RecordStorageLocation`, and AST inheritance/type queries.
- Integration role: shared utility for models/environments that need to propagate record state across assignments, copies, or cached return objects while respecting field modeling.
- Risks/study notes: `copyRecord()` has nuanced handling for base/derived compatibility and only copies intersecting modeled fields depending on source/destination shape. Equality is pointer/value equality of modeled substructure, not semantic deep equivalence beyond tracked state.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/SimplifyConstraints.cpp`
- Purpose: simplifies a set of boolean constraints by propagating literal truths/falsities, flattening conjunctions, and collapsing atom equivalence classes.
- Important symbols: `substitute`, `projectToLeaders`, `atomsInEquivalenceClass`, `simplifyConstraints`.
- Dependencies: `Arena`, `Formula`, `llvm::EquivalenceClasses`, and `llvm::SetVector`.
- Integration role: normalization/preprocessing pass for constraint sets, likely to reduce solver burden and improve debug summaries via `SimplifyConstraintsInfo`.
- Risks/study notes: simplification only reasons about top-level atom refs, negated atoms, equalities, and `And`; it does not attempt broader propositional simplification. Contradictions immediately collapse the entire set to literal `false`.

## `sources/llvm-project/clang/lib/Analysis/FlowSensitive/SmartPointerAccessorCaching.cpp`
- Purpose: detects smart-pointer-like APIs whose `operator*`, `operator->`, `get`, or `value` should be treated as returning the same underlying pointee for caching/model reuse.
- Important symbols: return-type helpers (`getLikeReturnType`, `valueLikeReturnType`, `pointerLikeReturnType`, `findReturnType`), AST matcher definitions (`smartPointerClassWithGetLike`, `smartPointerClassWithValueLike`, `smartPointerClassWithGetOrValue`, `pointerClass`), exported matcher builders, `getCanonicalSmartPointerLikeOperatorCallee`.
- Dependencies: AST/matcher APIs, canonical type comparisons, operator metadata.
- Integration role: shared matcher/canonicalization layer used by higher-level models (notably optional and statusor) to cache dereference/get-style results instead of inventing fresh objects on each const accessor.
- Risks/study notes: recognition is structural, based on const zero-arg methods and compatible return types; it does not inspect semantics. Profiles reportedly did not justify caching the method search itself, so type scanning remains linear over methods.
