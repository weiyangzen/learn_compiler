# Research: sources/coccinelle/bundles/menhirLib/menhir-20181113/src/grammarFunctor.ml

## Purpose
Transforms an unparameterized grammar AST into Menhir’s rich internal grammar representation, then computes key analyses and conflict-resolution services over that representation.

## Important APIs/Data Structures
- Public nested modules implement the grammar IR: `Nonterminal`, `Terminal`, `TerminalSet`, `TerminalMap`, `Symbol`, `SymbolSet`, `SymbolMap`, `Production`, `ProductionMap`.
- `GenericAnalysis` abstracts fixed-point grammar analyses and is instantiated as `NONEMPTY`, `NULLABLE`, `FIRST`, and `MINIMAL`.
- `FOLLOW` computes follow-style constraints via `FixSolver`.
- `Analysis` packages the exported query surface: nullable, first, follow, suffix analyses, and explanation strings.
- `Precedence` encapsulates shift/reduce and reduce/reduce conflict decisions.
- `OnErrorReduce` handles `%on_error_reduce` declarations.
- `diagnostics` emits warnings for unused precedence declarations.

## Control Flow
Functor application begins by indexing grammar symbols and synthesizing extra start nonterminals/productions. It populates production tables, attributes, precedence metadata, and token properties. It then runs fixed-point analyses for nonemptiness, nullability, first sets, and minimal witnesses; validates start symbols and emits warnings; computes follow sets lazily/on demand; constructs symbolic first/follow helpers for explanations; and exposes precedence and `%on_error_reduce` decision logic. Logging and `Time.tick "Analysis of the grammar"` execute when `verbose` is true.

## Dependencies
Heavy dependencies include `UnparameterizedSyntax`, `Syntax`, `Positions`, `Fix`, `FixSolver`, `Maps`, `Patricia`, `CompressedBitSet`, `Misc`, `CompletedNatWitness`, `InputFile`, `Error`, `Time`, and `Settings`.

## Integration Points
This module is the semantic backbone of Menhir. LR construction, default-reduction selection, invariant analysis, code generation, and interpretation all consume the symbols, productions, sets/maps, and analysis queries defined here.

## Risks
The module relies on extensive global invariants established by earlier passes. Many “should not happen” cases use assertions. Behavior around precedence usefulness and reduce/reduce ordering depends on source-file identity and textual ordering, so expansion/inlining can introduce subtle equal-precedence cases. The functor is large and side-effectful, making partial reuse difficult.

## Test/Build Signals
It emits grammar-size logs, warnings for empty-language nonterminals or unused precedences, and timing information. Many regressions surface as changed automata, conflict resolution, or parser diagnostics downstream.
