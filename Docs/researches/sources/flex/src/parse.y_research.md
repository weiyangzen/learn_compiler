# Research: sources/flex/src/parse.y

## Purpose
This file defines the Bison/Yacc grammar for flex input files. It parses section 1 declarations, section 2 rules, and option directives, while executing semantic actions that build character classes, NFA fragments, start conditions, EOF rules, and buffered action text.

## Important APIs/Data Structures
- Grammar entry and major nonterminals:
  - `goal`
  - `sect1`, `sect1end`
  - `sect2`
  - `flexrule`
  - `rule`, `re`, `series`, `singleton`
- Key parser-side globals:
  - `pat`, `scnum`, `currccl`
  - `trlcontxt`, `varlength`, `variable_trail_rule`
  - `scon_stk`, `scon_stk_ptr`
  - `headcnt`, `trailcnt`, `rulelen`
- Semantic helpers used through actions:
  - `scinstal`, `sclookup`
  - `cclinit`, `ccladd`, `cclnegate`
  - `mkstate`, `mkbranch`, `link_machines`, `mkrep`, `mkor`
  - `finish_rule`, `build_eof_action`, `check_options`

## Control Flow
1. `goal` initializes lexical state, parses section 1 declarations, validates options, then parses section 2 rules.
2. Section 1 actions install start conditions and apply `%option` assignments such as outfile, prefix, header, emit backend, and tables file.
3. For each rule, `initforrule` resets trailing-context and rule-shape state before parsing the regular expression.
4. Regex productions compose NFA fragments, handle precedence differences for POSIX versus flex repeat syntax, and track variable trailing context.
5. `flexrule` attaches the finished machine to the appropriate start conditions or emits `<<EOF>>` actions.
6. At the end of parsing, the default rule is synthesized and inserted into every start condition.

## Dependencies
- Includes `flexdef.h` and `tables.h`.
- Depends on tokens produced by `scan.l` and wrapped by `yylex.c`.
- Calls deeply into automata, symbol-table, and output-buffer helpers declared via `flexdef.h`.

## Integration Points
- This is the semantic center of scanner-spec compilation: the lexer tokenizes source text, this grammar interprets it, and `nfa.c` receives the resulting automaton-building calls.
- `%option` assignments here complement the command-line option handling in `main.c`.
- Character class and definition references integrate with symbol-table support in `sym.c`.

## Risks
- Many semantic effects live inside grammar actions, so parser readability is lower than the nominal grammar suggests.
- Trailing-context, start-condition, and bounded-repeat semantics are complex and sensitive to precedence configuration.
- The parser stores extensive state in globals rather than a parser object, which raises ordering and recovery risks.

## Test/Build Signals
- Any test that compiles a `.l` file exercises this grammar.
- Features explicitly represented here, such as `%option`, `%s`/`%x`, `<<EOF>>`, character class operators, and repeat precedence, should have dedicated regression coverage.
- Parser-generation artifacts (`parse.h` and the generated parser source) are a build signal that this file is part of the normal toolchain rather than dead code.
