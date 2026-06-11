## `sources/llvm-project/llvm/lib/TableGen/Record.cpp`
This is the core semantic/value layer for TableGen records. It implements the type system (`RecTy` and subclasses), initializer/value graph (`Init` and many subclasses), record storage (`Record`, `RecordVal`, `RecordKeeper`), uniquing/allocation, and reference resolution/folding.

- Purpose: canonicalize and manipulate TableGen types and values, resolve references/template arguments, instantiate anonymous defs, and provide typed accessors/error reporting for records.
- Important symbols/configuration:
  - `detail::RecordKeeperImpl`: owns the `BumpPtrAllocator`, singleton/shared types (`BitRecTy`, `IntRecTy`, etc.), singleton inits (`UnsetInit`, `true`/`false` bits), and many uniquing pools (`FoldingSet`, `DenseMap`, `StringMap`) for all init/type nodes.
  - Type layer: `BitRecTy`, `BitsRecTy`, `IntRecTy`, `StringRecTy`, `ListRecTy`, `DagRecTy`, `RecordRecTy`, plus `resolveTypes()`.
  - Init layer: concrete/scalar nodes (`UnsetInit`, `BitInit`, `BitsInit`, `IntInit`, `StringInit`, `DefInit`), symbolic/reference nodes (`ArgumentInit`, `VarInit`, `VarBitInit`, `FieldInit`, `VarDefInit`), and operator nodes (`UnOpInit`, `BinOpInit`, `TernOpInit`, `FoldOpInit`, `IsAOpInit`, `ExistsOpInit`, `InstancesOpInit`, `CondOpInit`, `DagInit`).
  - Resolution helpers: `MapResolver`, `RecordResolver`, `TrackUnresolvedResolver`, `HasReferenceResolver`.
  - Record mutation/queries: `Record::resolveReferences`, `VarDefInit::instantiate`, typed getters like `getValueAsString`, `getValueAsDag`, etc.
- Dependencies:
  - Heavy use of LLVM ADTs (`FoldingSet`, `DenseMap`, `StringMap`, `SmallVector`, `ArrayRef`) and allocator infrastructure.
  - Diagnostics go through `PrintFatalError`, `PrintError`, `PrintWarning`.
  - `Regex` is used by `!match` and `!instances`.
- Integration role:
  - This file is the execution engine for TableGen expressions after lexing/parsing.
  - Backends consume `RecordKeeper`/`Record` APIs exposed here; higher-level utilities like set expansion depend on `Init`, `DagInit`, `DefInit`, and typed record access implemented here.
- Risks:
  - Resolution/folding is phase-sensitive: several ops behave differently before vs. during final resolution (`CAST`, `!exists`, `!instances`, anonymous/self references).
  - Many operations hard-fail with diagnostics on malformed input (`!cast`, DAG accessors, division/shift bounds, regex validity, missing fields).
  - `VarDefInit::instantiate()` mutates the `RecordKeeper` by creating and registering anonymous defs; callers must understand that resolution can allocate new records.
  - Pointer-based uniquing/pooling assumes all participating nodes belong to the same `RecordKeeper`; cross-keeper mixing would be invalid.
  - Recursive references are guarded with stacks/caches, but behavior depends on resolvers not bypassing those safeguards.
- Study notes:
  - Start with `RecordKeeperImpl` to understand ownership and interning.
  - Then trace `TypedInit::getCastTo`, `Init::resolveReferences`, and each `Fold()` method; most semantics live there.
  - For dynamic behavior, `VarDefInit::instantiate()` and `Record::resolveReferences()` are the key lifecycle points.

## `sources/llvm-project/llvm/lib/TableGen/SetTheory.cpp`
This file implements a small evaluator for DAG-based set expressions that produce ordered sets of `Record*`.

- Purpose: evaluate TableGen set expressions and expandable defs into ordered unique collections for backends.
- Important symbols/configuration:
  - `SetTheory::Operator` and `SetTheory::Expander` are the two extension points.
  - Built-in operators registered in `SetTheory::SetTheory()`: `add`, `sub`, `and`, `shl`, `trunc`, `rotl`, `rotr`, `decimate`, `interleave`, `sequence`.
  - `FieldExpander` expands a def by evaluating one named field as a set expression.
  - `evaluate()` dispatches on `DefInit`, `ListInit`, or `DagInit`.
  - `expand()` memoizes expansions in `Expansions` and selects an expander by superclass name.
- Dependencies:
  - Relies directly on `Record.h` classes (`Record`, `RecordKeeper`, `DagInit`, `DefInit`, `ListInit`, `IntInit`, `StringInit`).
  - Uses TableGen diagnostics for argument/type errors.
- Integration role:
  - This is a backend utility layer: defs can either be atomic set elements or “expandable” containers interpreted via class-specific expanders.
  - Operator names are matched by the DAG operator record’s name, so the parser/record system provide the syntax tree and this file provides execution semantics.
- Risks:
  - Operator validation is strict and mostly fatal: wrong arity, wrong operand type, out-of-range `sequence` bounds, or unknown operators abort processing.
  - `expand()` breaks recursive expansion by creating an empty cached entry before recursive evaluation; that avoids infinite recursion but means recursive definitions resolve through partially populated cache state.
  - Expander dispatch is based on superclass names and iteration order of `getSuperClasses()`, so ambiguous class hierarchies may depend on superclass ordering.
  - `sequence` assumes defs exist for every formatted name in range and reevaluates each result via `expand()`.
- Study notes:
  - Read `evaluate()` first; it defines the accepted expression shapes.
  - Then inspect the built-in operator structs to understand the available set algebra and ordering behavior.
  - Finally trace `expand()` to see how class-based expansion plugs into normal def handling.

## `sources/llvm-project/llvm/lib/TableGen/StringMatcher.cpp`
This is a code generator that emits C++ string-matching logic from a set of `(key, action-code)` pairs.

- Purpose: synthesize efficient nested `switch`/`memcmp` matcher code over a known string set.
- Important symbols/configuration:
  - `FindFirstNonCommonLetter()` finds the first character position where a same-length bucket diverges.
  - `StringMatcher::EmitStringMatcherForChar()` recursively emits per-character matching logic.
  - `StringMatcher::Emit()` groups input strings by length, emits a top-level `switch` on `.size()`, then delegates per bucket.
  - `IgnoreDuplicates` controls whether duplicate keys are fatal once a full-key match is reached.
  - `StrVariableName` and `OS` are the key output parameters used implicitly by the class.
- Dependencies:
  - Pure codegen utility using `raw_ostream`, STL/ADT helpers, and `report_fatal_error`.
  - Generated code assumes access to `memcmp` and an indexable string-like variable named by `StrVariableName`.
- Integration role:
  - Used by TableGen backends to emit specialized matchers rather than doing runtime map lookups.
  - Output is C++ source, not an interpreted matcher.
- Risks:
  - Emission does not robustly escape arbitrary chars/strings; comments note FIXME/TODO around general escaping.
  - Duplicate keys are only detected at the terminal emit point.
  - Generated code assumes all earlier length/character guards make later indexing safe.
  - Embedded action code is inserted line-by-line with indentation but otherwise trusted verbatim.
- Study notes:
  - The algorithm is length partitioning first, then trie-like branching by character.
  - The “single bucket” fast path collapses common prefixes into one `if` or `memcmp`, reducing emitted nesting.

## `sources/llvm-project/llvm/lib/TableGen/StringToOffsetTable.cpp`
This file builds and emits a deduplicated concatenated string table plus offsets into it.

- Purpose: intern strings into one aggregate buffer and emit C++ definitions for table-backed lookup.
- Important symbols/configuration:
  - `GetOrAddStringOffset()` inserts into `StringOffset` and appends to `AggregateString` only on first sighting.
  - `AppendZero` controls whether strings are null-terminated in the aggregate.
  - `EmitStringTableDef()` emits storage plus an `llvm::StringTable` wrapper.
  - `EmitLongStrLiterals` selects between one large string-literal form and a character-array fallback for MSVC long-literal issues.
  - `ClassPrefix` and `UsePrefixForStorageMember` affect symbol naming/storage linkage.
  - `EmitString()` emits the aggregate as escaped multi-line string literal chunks.
- Dependencies:
  - Uses LLVM formatting/output support and TableGen error handling.
  - `EmitStringTableDef()` depends on `llvm::StringTable` expectations from generated consumer code.
- Integration role:
  - Backend support utility for generated tables that need compact string storage and stable offsets.
  - Emits source-level storage definitions, so it sits on the ABI/codegen boundary.
- Risks:
  - `EmitStringTableDef()` hard-fails if `AppendZero` is false because `llvm::StringTable` requires null terminators.
  - The implementation assumes the aggregate starts with an empty string and ends with a terminator; assertions enforce that layout during emission.
  - Large-output behavior differs by `EmitLongStrLiterals`; build configuration must match compiler limits.
- Study notes:
  - Focus on the storage layout invariant: deduplicated strings, optional trailing `\0`, offset equals previous aggregate length.
  - `EmitStringTableDef()` is the more important path for generated structured tables; `EmitString()` is a raw literal emitter.

## `sources/llvm-project/llvm/lib/TableGen/TGLexer.cpp`
This is the TableGen lexer implementation, including includes, comments, literals, bang operators, and a small preprocessor.

- Purpose: tokenize `.td` source buffers from `SourceMgr`, manage include transitions, and implement `#ifdef/#ifndef/#else/#endif/#define`.
- Important symbols/configuration:
  - `isValidIDChar()` and `lexMacroName()` define identifier/macro syntax.
  - `LexToken()` is the main dispatcher over punctuation, identifiers, numbers, strings, comments, `include`, `$var`, code fragments, and `!operators`.
  - `LexIdentifier()` maps keywords and handles `include` specially through `LexInclude()`.
  - `LexNumber()` supports decimal, hex (`0x`), and binary (`0b`) literals, with binary returning `BinaryIntVal`.
  - `LexBracket()` recognizes `[{ ... }]` code fragments.
  - `LexExclaim()` maps textual bang operators to `tgtok` enum values; this must stay aligned with parser/operator support.
  - Preprocessor flow is implemented by `prepIsDirective`, `lexPreprocessor`, `prepSkipRegion`, `prepSkipDirectiveEnd`, `prepExitInclude`, and `prepReportPreprocessorStackError`.
- Dependencies:
  - Uses `SourceMgr`/`MemoryBuffer` for buffer management and include tracking.
  - Diagnostics are emitted through TableGen error helpers.
  - `strtoull`/`strtoll` and `errno` handle numeric conversion/range checking.
- Integration role:
  - Front-end entry point before parsing; it defines the token vocabulary and the exact lexical/preprocessor behavior the parser sees.
  - Include/dependency tracking also feeds build integration through `Dependencies`.
- Risks:
  - Preprocessor support is intentionally limited: only macro presence, no macro expansion, and only comments/whitespace allowed after directives.
  - Preprocessor control stacks are file-local across includes; unmatched directives across include boundaries are rejected by design.
  - `LexExclaim()` token mapping must stay synchronized with parser support and semantic implementation in `Record.cpp`.
  - Number lexing has nuanced behavior around identifiers starting with digits after paste-like constructions.
  - Code fragment and comment lexing can span buffers/lines and fail hard on unterminated constructs.
- Study notes:
  - Read `LexToken()` first to understand token classes.
  - Then study `lexPreprocessor()` plus `prepSkipRegion()`; that is the nontrivial control-flow in this file.
  - `processEOF()` is important for understanding how include-file exits re-enter the parent buffer.

## `sources/llvm-project/llvm/lib/TableGen/TGLexer.h`
This header declares the lexer API, token enum, and the internal preprocessing state machine.

- Purpose: define the TableGen token set and expose the lexer interface/state queried by the parser.
- Important symbols/configuration:
  - `namespace tgtok::TokKind`: complete token inventory, including punctuation, literals, keywords, object-start markers, and bang operators.
  - Helper predicates `isBangOperator`, `isObjectStart`, `isStringValue` encode parser-facing token categories.
  - `TGLexer` public API: constructor, `Lex()`, dependency access, current token/value accessors, and source locations.
  - Stored token payloads: `CurStrVal` for string-like tokens, `CurIntVal` for numeric tokens, plus `getCurBinaryIntVal()` width calculation.
  - Preprocessor state:
    - `DefinedMacros`
    - `PreprocessorControlDesc`
    - `PrepIncludeStack`
    - helper methods for directive detection, skipping, and error handling
- Dependencies:
  - Depends on LLVM support types (`StringRef`, `StringSet`, `SmallVector`, `SMLoc`, `SMRange`) and `SourceMgr`.
- Integration role:
  - Shared contract between lexer and parser: parser logic depends on stable token ordering/category ranges and payload access rules defined here.
  - The header also documents the preprocessor model and include-stack invariants used by the implementation.
- Risks:
  - Enum range markers (`OBJECT_START_FIRST/LAST`, `BANG_OPERATOR_FIRST/LAST`, `STRING_VALUE_FIRST/LAST`) are structural invariants; adding tokens in the wrong place will silently break category predicates.
  - `getCurIntVal()` only accepts `IntVal`, while binary numbers require `getCurBinaryIntVal()`; callers must distinguish them correctly.
  - Preprocessor comments in the header make clear that cross-file `#ifdef` nesting is forbidden; parser/build expectations must not assume C-preprocessor semantics.
- Study notes:
  - This header is useful as the parser contract reference.
  - When adding syntax, updates usually need to be coordinated across `TokKind`, `LexExclaim()`/keyword handling in `.cpp`, and semantic support in `Record.cpp`.
