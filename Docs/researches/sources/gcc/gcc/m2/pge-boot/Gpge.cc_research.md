# Research: sources/gcc/gcc/m2/pge-boot/Gpge.cc

## Purpose

`Gpge.cc` is the generated C++ translation of GNU Modula-2's `pge` EBNF parser generator. The file parses a grammar description format, stores that grammar as linked descriptor trees, computes nullable/first/follow properties, checks for ambiguity and left-recursion symptoms, and emits either pretty-printed grammar text or generated Modula-2 parser code. It also preserves user-supplied prologue/declaration/epilogue code fragments and can synthesize support code for parser error recovery.

## Important APIs/Data Structures

The core grammar IR is a set of linked node types:

- `pge_ProductionDesc` (`pge__T2_r`) represents one grammar production, with `statement`, cached `first`, `firstsolved`, `followinfo`, `description`, and `next` links.
- `pge_StatementDesc` (`pge__T3_r`) holds a production name (`ident`) and its right-hand-side expression (`expr`).
- `pge_ExpressionDesc` (`pge__T4_r`) points to a linked list of alternatives via `term`.
- `pge_TermDesc` chains a sequence of `pge_FactorDesc` values and alternative terms with `next`.
- `pge_FactorDesc` (`pge__T5_r`) is the main tagged union for grammar atoms. `type` distinguishes identifier references, literals, grouped subexpressions, optionals, repetitions, and inline Modula-2 code (`pge_id`, `pge_lit`, `pge_sub`, `pge_opt`, `pge_mult`, `pge_m2`).
- `pge_FollowDesc` stores analysis state per node: `follow`, `epsilon`, `reachend`, and `calcfollow`.
- `pge_SetDesc` is a linked set element used for explicit first/follow declarations and computed token sets.
- `pge_CodeDesc` and `pge_CodeHunk` store inline code fragments plus source indentation.

Global mutable state drives the single-pass parser and later passes. Important globals include:

- `HeadProduction` / `TailProduction` / `CurrentProduction` for the production list.
- `CurrentExpression`, `CurrentTerm`, `CurrentFactor`, `CurrentIdent`, `CurrentSetDesc` for parser construction state.
- `Aliases`, `ReverseAliases`, `Values`, `ReverseValues` (`SymbolKey_SymbolTree`) for literal/token aliasing and stop-set numbering.
- `CodePrologue`, `CodeDeclaration`, `CodeEpilogue` plus `LinePrologue`, `LineDeclaration`, `LineEpilogue` for preserved source fragments.
- mode flags such as `PrettyPrint`, `EmitCode`, `ErrorRecovery`, `Debugging`, `Texinfo`, `Sphinx`, `FreeDocLicense`, `SuppressFileLineTag`.

Externally visible integration is through `_M2_pge_init`, which immediately calls `Init()`. The file otherwise exposes no public API; almost all behavior is internal static procedures.

Key internal procedures are grouped by responsibility:

- Parsing: `Main`, `Header`, `Decls`, `Footer`, `Rules`, `Defs`, `Production`, `Statement`, `Expression`, `Term`, `Factor`, `Literal`, `Token`, `Special`.
- Name/code capture: `GetName`, `GetCodeFragment`, `CodeFragmentPrologue`, `CodeFragmentDeclaration`, `CodeFragmentEpilogue`, `Modula2Code`.
- Graph repair and analysis: `BackPatchIdentToDefinitions`, `CalcEpsilonProduction`, `CalcReachEndProduction`, `CalculateFirstAndFollow`, `CalcFirstFactor`, `CalcFollowFactor`, `TestForLALR1`, `CheckComplete`.
- Emission: `EmitRules`, `EmitRule`, `CodeProduction`, `RecoverProduction`, `EmitSupport`, `EmitSetTypes`, `EmitDescribeStop`, `EmitDescribeError`.

## Control Flow

Program entry is `_M2_pge_init`, which calls `Init()`. `Init()` initializes global state, token/procedure defaults, symbol trees, and code-fragment slots, then calls `ParseArgs()` to set feature flags, open the input grammar, and optionally open the output sink.

Parsing begins with `Main()`, which enforces the file structure:

1. `Header()` parses `% module <name>` and captures the prologue via `StartModName()` and `CodeFragmentPrologue()`.
2. `Decls()` parses `% declaration <name>` and captures declaration text.
3. `Footer()` parses the closing `% module <name>` and captures the epilogue.
4. `Rules()` parses `% rules`, zero or more definition directives, and the main `BNF ... FNB` grammar block.

Directive parsing in `Defs()` supports:

- `special` rules, which create pre-solved productions with explicit first/follow sets.
- `token` literal-to-token alias definitions.
- `error`, `tokenfunc`, and `symfunc` directives, which override the generated parser's helper procedure names.

Grammar parsing is recursive descent:

- `Statement()` resolves or creates a production shell, parses `:=`, builds a fresh expression tree, and assigns it to the production.
- `Expression()` builds an alternative list separated by `|`.
- `Term()` builds an ordered list of factors.
- `Factor()` distinguishes references, literals, grouped `(...)`, optional `[...]`, repetition `{...}`, and inline `% ... %` code snippets.

After the grammar is parsed successfully, `PostProcessRules()` runs the semantic passes:

1. `BackPatchIdentToDefinitions()` links identifier references to their defining productions.
2. `WhileNotCompleteDo(DoEpsilon)` repeatedly computes epsilon/nullability and reach-end information until no node changes.
3. `CheckComplete()` flags unresolved `reachend` states as likely left recursion or incompletely solvable rules.
4. `WhileNotCompleteDo(CalculateFirstAndFollow)` computes first/follow sets, including backpatching explicit set references.
5. `TestForLALR1()` detects overlapping alternative first sets and constrained-empty ambiguities.

Emission depends on flags:

- `Debugging` or `PrettyPrint` causes `EmitRules()` to output the grammar in annotated/pretty form.
- Otherwise, `Init()` writes the generated parser module banner, replays captured prologue/declaration/epilogue code, optionally emits error-recovery support via `EmitSupport()`, and emits one generated procedure per non-special production.
- `EmitRule()` selects `RecoverProduction()` when error recovery is enabled, otherwise `CodeProduction()`.

Inline Modula-2 code is buffered inside `pge_CodeHunk` lists. `CodeFactor()` delays `pge_m2` factor emission with `ChainOn()`/`FlushCode()` so semantic actions are inserted at appropriate parse points.

## Dependencies

The file depends entirely on adjacent GNU Modula-2 runtime/support headers:

- Lexing/input: `Gbnflex.h`, `GPushBackInput.h`.
- Strings and names: `GStrLib.h`, `GDynamicStrings.h`, `GNameKey.h`, `GASCII.h`, `GStrIO.h`.
- Symbol tables and collections: `GSymbolKey.h`, `GLists.h`.
- Output and stdio: `GOutput.h`, `GStdIO.h`.
- Runtime, memory, and system helpers: `GStorage.h`, `Gmcrts.h`, `GM2RTS.h`, `GSYSTEM.h`, `Glibc.h`, `GArgs.h`, `GDebug.h`, `GNumberIO.h`.

Operationally important external APIs include:

- `bnflex_*` for tokenization, source opening, token lookahead, pushback, and debug mode.
- `PushBackInput_*` for line/column tracking and user-facing warnings.
- `Storage_ALLOCATE` / `Storage_DEALLOCATE` for all node allocation.
- `SymbolKey_*` and `NameKey_*` for interned symbol/name storage and reverse lookups.
- `Output_*` and `StrIO_*` for generated output and diagnostics.
- `M2RTS_HALT` / `libc_exit` for fatal termination.

## Integration Points

This file sits at the boundary between a grammar source file and generated Modula-2 parser output.

- It expects a `bnflex` lexer/token contract with token kinds such as `bnflex_codetok`, `bnflex_identtok`, `bnflex_BNFtok`, `bnflex_FNBtok`, and literal quote tokens.
- It emits procedure names and stop-set types into the output module, using configurable helper names from grammar directives (`ErrorProcArray`, `ErrorProcString`, `TokenTypeProc`, `SymIsProc`).
- The generated code assumes downstream Modula-2 support routines such as `Error`, `ErrorS`, token-enum names, and set membership checks exist or match the configured aliases.
- Build comments indicate external manipulation by `sed` in `buildpg`, specifically around the `Main(...)` and `WasNoError` lines in `Init()`, so build scripts depend on exact source text at those points.
- `EmitSupport()` is coupled to token numbering in `Values`/`ReverseValues`; generated stop-set types and diagnostics depend on all token/literal aliases having been collected during parsing.

## Risks

- The file is generated from `pge.mod`, so direct edits are likely to be overwritten. The header explicitly says it is auto-generated.
- The implementation is heavily stateful. Parsing, analysis, and emission mutate global cursors and mode flags, which makes reentrancy and partial reuse unsafe.
- `Modula2Code()` uses local variables such as `i` without visible initialization before calling `Add()`. In the generated C++ this is a concrete undefined-behavior risk if the initial branch uses the `(*p == NULL) || ((*i) > MaxCodeHunkLength)` test with an indeterminate `i`.
- Many failures are handled by warnings plus `WasNoError = false`, but several semantic issues call `M2RTS_HALT(-1)` immediately. Integration code must treat malformed grammars as fatal.
- Ambiguity checks are limited to first-set intersections and constrained-empty cases; they do not imply full parser correctness beyond the generator's intended LL/LALR-adjacent heuristics.
- Left recursion is detected indirectly through unresolved `reachend`/epsilon propagation, so diagnostics may be delayed until post-processing and may identify a cluster of associated rules rather than a single root cause.
- Memory ownership is mostly append-only. Aside from temporary set disposal, grammar nodes and code hunks are not reclaimed during normal execution.

## Test/Build Signals

File-local signals indicate how this unit is expected to be exercised:

- The top comment states it is generated from `pge.mod` by `mc`, so the authoritative source is elsewhere and regeneration is part of the build.
- `Init()` comments note that two lines are manipulated by `sed` in `buildpg`, which is a strong build-pipeline dependency.
- `DisplayHelp()` documents supported CLI modes: `-p` pretty print, `-d` debug, `-e` disable error recovery, `-c` suppress embedded parser-rule code, `-t`/`-x` alternate formatting, `-f` Free Documentation header, `-o` output path.
- Successful runs should either emit pretty-printed rules or a full Modula-2 parser module containing preserved prologue/declaration/epilogue text plus generated procedures.
- Failure signals are textual diagnostics through `PushBackInput_WarnError`/`WarnError1`, `WasNoError` being cleared, and possible process termination through `M2RTS_HALT(-1)` or `libc_exit(1)`.
- Debug mode (`-d`) enables `bnflex_SetDebugging(true)` and causes intermediate analysis output such as first/follow computations and ambiguity traces, which is useful when validating grammar changes.
