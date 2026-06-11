## `sources/llvm-project/llvm/include/llvm/Analysis/ValueTracking.h`
- Declares LLVM’s main value-reasoning surface for optimization passes: known bits/ranges, FP class facts, pointer provenance, overflow, poison/undef propagation, select/min-max idioms, recurrence detection, and control-flow implication.
- Key configuration/constants are `MaxAnalysisRecursionDepth` and `MaxLookupSearchDepth`; many APIs also take `SimplifyQuery`, `DataLayout`, `AssumptionCache`, `DominatorTree`, `TargetLibraryInfo`, and optional context instructions for flow-sensitive reasoning.
- Important symbol clusters:
  - Integer/pointer facts: `computeKnownBits`, `MaskedValueIsZero`, `ComputeNumSignBits`, `ComputeMaxSignificantBits`, `computeConstantRange*`.
  - FP facts: `computeKnownFPClass`, `cannotBeNegativeZero`, `isKnownNeverNaN`, `computeKnownFPSignBit`, `isKnownIntegral`.
  - Pointer/object analysis: `GetPointerBaseWithConstantOffset`, `getUnderlyingObject[s]`, `getArgumentAliasingToReturnedPointer`, `findAllocaForValue`, string/constant-array helpers.
  - Safety/UB: `isSafeToSpeculativelyExecute*`, `mayHaveNonDefUseDependency`, `mustTriggerUB`, `programUndefinedIf*`, `isGuaranteedNotToBe*`.
  - Pattern matching: `matchSelectPattern`, min/max helpers, simple recurrence matchers, implied-condition helpers.
- Dependencies are broad across LLVM IR analysis infrastructure and this header is a hub for InstCombine, GVN, vectorization, codegen legality, and other transforms that need fast semantic proofs.
- Risks: many predicates are context-sensitive and easy to misuse if `SQ`/`DT`/`CxtI` are inconsistent; recursive reasoning is intentionally depth-limited; poison vs undef vs UB are separated carefully; pointer aliasing helpers explicitly are not replacement-equivalence APIs.
- Study notes: read this header by domain rather than top-to-bottom. The most reusable entry points are `computeKnownBits`, `computeKnownFPClass`, `getUnderlyingObject[s]`, `isSafeToSpeculativelyExecute`, and the select/min-max matchers.

## `sources/llvm-project/llvm/include/llvm/Analysis/VecFuncs.def`
- Macro-driven data table that maps scalar math functions and LLVM math intrinsics to vector-library entry points, vectorization factors, ABI prefixes, masking behavior, and sometimes calling convention.
- Core macro/config surface: `FIXED`, `SCALABLE`, `NOMASK`, `MASKED`, `NOCC`, and consumer-supplied `TLI_DEFINE_VECFUNC`. The file is meant to be included repeatedly under different `TLI_DEFINE_*` selectors.
- It contains per-library/per-platform blocks for Accelerate, Darwin `libsystem_m`, x86 `libmvec`, AArch64 `libmvec`, MASSV, SVML, SLEEF variants, ArmPL, AMDLibM, and scalable/RISCV SLEEF mappings.
- Integration role: this is effectively source data for vector-function databases used by `TargetLibraryInfo`-adjacent code and vectorizers when replacing scalar calls with ABI-compatible vector calls.
- Dependencies are implicit rather than included: consumers must provide compatible macro signatures and types such as `ElementCount`, `std::optional`, and `CallingConv`.
- Risks: the macro arity changes across blocks, especially where masked/scalable forms add calling convention fields; ABI prefix or mask mismatches would silently break vector call selection; duplicate scalar names intentionally coexist across widths and ABIs.
- Study notes: treat this as declarative metadata, not logic. To understand behavior, pair it with the code that defines `TLI_DEFINE_VECFUNC` and the VFABI/vector-library lookup code.

## `sources/llvm-project/llvm/include/llvm/Analysis/VectorUtils.h`
- Declares vectorizer support utilities: scalar-to-vector call mapping, intrinsic vectorization queries, shuffle/mask/splat helpers, metadata propagation, minimum-value-size analysis, and interleaved-memory analysis.
- `VFDatabase` is the front-end for vector-call lookup. It inspects `vector-function-abi-variant` metadata via `VFABI::getVectorVariantNames` and `tryDemangleForVFABI`, caches `VFInfo` mappings per `CallInst`, and exposes `getVectorizedFunction()` / `hasMaskedVariant()`.
- Utility APIs fall into clear groups:
  - Intrinsic classification: `isTriviallyVectorizable`, `isVectorIntrinsicWithScalarOpAtArg`, `getVectorIntrinsicIDForCall`, interleave/deinterleave intrinsic helpers.
  - Vector/shuffle reasoning: `getSplatValue`, `isSplatValue`, shuffle scaling/widening/narrowing, slide-pair detection, demanded-element propagation.
  - Codegen construction helpers: `createInterleaveMask`, `createStrideMask`, `createSequentialMask`, `concatenateVectors`, mask predicates.
  - Metadata/value-size helpers: `computeMinimumValueSizes`, `uniteAccessGroups`, `intersectAccessGroups`, `propagateMetadata`.
- `InterleaveGroup<InstTy>` models one stride-based load/store family with factor, direction, alignment, sparse membership, and insertion position. `InterleavedAccessInfo` drives loop analysis using `PredicatedScalarEvolution`, `LoopAccessInfo`, dominance, and dependence data.
- Integration role is directly in loop/vectorization pipelines and legality/profitability reasoning for vector code generation.
- Risks: `VFDatabase` asserts that mapped vector functions exist in the module; interleave grouping uses raw ownership and explicit invalidation; legality depends on valid dependence info and predication assumptions; shuffle scaling APIs assume exact width relationships.
- Study notes: the highest-value reads are `VFDatabase`, `InterleaveGroup`, and `InterleavedAccessInfo`; the rest are focused, reusable helpers around masks, shuffles, and metadata.

## `sources/llvm-project/llvm/include/llvm/Analysis/WithCache.h`
- Small template wrapper that attaches lazily-computed `KnownBits` to a pointer argument, intended to avoid repeated `computeKnownBits()` work.
- Template constraints/symbols:
  - `Arg` must be a pointer type.
  - Constness is preserved with `conditionally_const_t`.
  - `PointerIntPair<PointerType, 1, bool>` stores both the pointer and a “cache present” bit.
  - `calculateKnownBits()` computes via `computeKnownBits(Pointer.getPointer(), Q, 0)`.
- Public API is intentionally pointer-like: `getValue()`, `getKnownBits()`, `hasKnownBits()`, conversion/operator `->`, operator `*`.
- Integration role is visible from `ValueTracking.h`: some APIs accept `WithCache<const Value *>` so callers can share known-bits results across related overflow/bitwise checks.
- Risks: the cached `KnownBits` are stored once per wrapper instance, but computation depends on `SimplifyQuery`; correct use therefore requires a consistent query/context when reusing the same wrapper.
- Study notes: this is infrastructure, not policy. It is most useful when tracing how value-tracking code avoids recomputing the same facts.

## `sources/llvm-project/llvm/include/llvm/AsmParser/AsmParserContext.h`
- Declares a registry that maps LLVM IR constructs to source file locations and back, populated optionally by the textual IR parser.
- Data model:
  - Forward maps: `DenseMap<Function*, FileLocRange>`, `DenseMap<BasicBlock*, FileLocRange>`, `DenseMap<Value*, FileLocRange>`.
  - Inverse maps: `IntervalMap<FileLoc, ...>` for functions, blocks, instructions/arguments, plus a separate `ReferencedValues` interval map.
  - `Value*` storage intentionally combines instructions and function arguments.
- API splits cleanly into lookup and population: `get*Location`, `get*AtLocation`, `getValueReferencedAtLocation`, and `add*Location`.
- Integration role: supports diagnostics, source-to-IR navigation, and parser tooling that needs “what IR node was at this textual location?” answers after `.ll` parsing.
- Dependencies are `FileLoc.h`, `DenseMap`, `IntervalMap`, and core IR pointer types.
- Risks: lookups return `nullptr`/`std::nullopt` when coverage is missing or a queried range is not uniquely occupied; precision depends entirely on parser-side population.
- Study notes: the inverse maps are half-open interval maps keyed by `FileLoc`, so understanding `FileLocRange` semantics is necessary to interpret query behavior.

## `sources/llvm-project/llvm/include/llvm/AsmParser/FileLoc.h`
- Defines the minimal source-location primitives used by the assembler parser: `FileLoc` for a 0-based `Line`/`Col`, and `FileLocRange` for a half-open range `[Start, End)`.
- Important operators/semantics:
  - `FileLoc` implements `==`, `<`, `<=`.
  - `FileLocRange` asserts `Start <= End`.
  - `contains(FileLoc)` and `contains(FileLocRange)` both use half-open semantics.
- Integration role: shared currency for lexer/parser location tracking and `AsmParserContext` interval indexing.
- Risks: end positions are exclusive, which is easy to mishandle if a caller expects closed intervals; numbering is explicitly 0-based.
- Study notes: this file is deliberately tiny. Most behavior comes from how parser/lexer code creates ranges from token boundaries.

## `sources/llvm-project/llvm/include/llvm/AsmParser/LLLexer.h`
- Declares the lexer for LLVM textual IR (`.ll`) files, including tokenization state, numeric/string payload storage, diagnostics, and token-position tracking.
- Core state includes current/previous token pointers (`CurPtr`, `TokStart`, `PrevTokEnd`), current token kind/value payloads (`StrVal`, `UIntVal`, `TyVal`, `APFloatVal`, `APSIntVal`), `SourceMgr`, `LLVMContext`, and `IgnoreColonInIdentifiers`.
- Public API:
  - `Lex()` advances and returns `lltok::Kind`.
  - Getters expose token location and typed payloads.
  - `setIgnoreColonInIdentifiers()` switches whether `foo:` lexes as a label token or identifier plus colon.
  - `getTokLineColumnPos()` / `getPrevTokEndLineColumnPos()` provide 0-based positions through `SourceMgr`.
  - `ParseError()` and `Warning()` integrate lexer/parser diagnostics.
- Private surface shows the grammar split: specialized `Lex*` methods for identifiers, numeric forms, sigils (`@`, `%`, `!`, `$`, `^`, `#`), quoted forms, hex/int/float parsing, and comment skipping.
- Integration role: feeds `LLParser` and provides exact token-boundary positions that can back source-location recording such as `AsmParserContext`.
- Risks: error precedence is explicitly managed with `ErrorPriority`; colon handling alters tokenization mode; correctness of hex/FP conversion helpers is critical because token payloads are stored in typed form, not as raw text.
- Study notes: to understand textual IR syntax support, follow `LexToken()` dispatch into the specialized `Lex*` helpers and compare that with the token kinds in `LLToken.h`.
