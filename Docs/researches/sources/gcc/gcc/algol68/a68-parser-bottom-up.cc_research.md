# Research: sources/gcc/gcc/algol68/a68-parser-bottom-up.cc

## Purpose
This file implements the hand-coded bottom-up parser for Algol 68 after scanning and initial top-down bracketing. Its job is to turn partially structured node phrases into a fully reduced parse tree, recover from syntax errors where possible, and normalize many language constructs into stable nonterminals for later semantic passes.

## Important APIs/data structures
- Public drivers:
  - `a68_bottom_up_parser(NODE_T *p)` parses either a particular program or a prelude packet.
  - `a68_bottom_up_error_check(NODE_T *p)` performs post-parse structural validation.
  - `a68_rearrange_goto_less_jumps(NODE_T *p)` reclassifies identifier-based jumps after symbol tables are known.
- Core internal engine:
  - `reduce(...)` matches an attribute sequence at a phrase head and rewrites the tree with `a68_make_sub`.
  - `reduce_branch(NODE_T *q, a68_attribute expect)` recursively parses a subphrase with context-sensitive expectations.
  - `recover_from_error(...)` synthesizes fallback subtree kinds to limit cascaded diagnostics.
- Major reduction stages:
  - `reduce_declarers`, `reduce_primary_parts`, `reduce_primaries`, `reduce_format_texts`, `reduce_secondaries`, `reduce_formulae`, `reduce_tertiaries`, `reduce_units`, `reduce_declaration_lists`, `reduce_serial_clauses`, `reduce_enquiry_clauses`, `reduce_collateral_clauses`, and `reduce_enclosed_clauses`.
- Tree representation is phrase-based: siblings are linked with `NEXT/PREVIOUS`, nested ranges hang from `SUB`, and reductions replace a phrase prefix with a new enclosing node.

## Control flow
- `a68_bottom_up_parser` starts by stripping superfluous semicolons, then dispatches to `reduce_prelude_packet` for module packets or `reduce_particular_program` otherwise.
- Both packet drivers first extract declarations relevant to their context. `reduce_particular_program` also pre-extracts labels before reducing the program to `PARTICULAR_PROGRAM`.
- `reduce_branch` is the recursive orchestrator for subtrees. It extracts indicants, priorities, operators, declarations, and labels for the subphrase, elaborates bold tags, reduces declarers, recursively parses nested branches according to the introducing token, and then runs staged reductions from primaries up through clauses and module texts.
- `reduce(...)` is the generic rewrite primitive. It supports `STOP`-terminated attribute sequences, wildcard matching for recovery, and optional note hooks for warnings/errors before committing a reduction.
- Expression parsing mixes strategies:
  - monadic operators are handled inside `reduce_dyadic`,
  - dyadic expressions are reduced priority-by-priority in `reduce_formulae`,
  - right-associative constructs such as assignations and routine texts are handled by `reduce_right_to_left_constructs`.
- Clause parsing is heavily context-driven. `reduce_enclosed_clauses` knows how to turn bracketed/opened branches into `ARGUMENT`, `BOUNDS`, `CLOSED_CLAUSE`, `ACCESS_CLAUSE`, conditional/case/conformity forms, loop parts, and format text collections.
- If a branch cannot be reduced to exactly one node of the expected shape, `recover_from_error` emits a diagnostic and manufactures a best-effort subtree kind to contain later damage.
- After parsing, `a68_bottom_up_error_check` enforces additional semantic-ish syntax rules such as valid boolean picture counts and `pub` declarations only inside module definitions. `a68_rearrange_goto_less_jumps` then walks the finished tree and upgrades label references into `JUMP` nodes when symbol lookup proves they target labels.

## Dependencies
- Includes `a68.h` and `a68-pretty-print.h`.
- Relies on extraction/symbol-table helpers from `a68-parser-extract.cc`, keyword/attribute helpers, phrase formatting, lexical-level predicates, and many allocator/mutation helpers such as `a68_new_node`, `a68_make_sub`, and `a68_is_one_of`.
- Uses `setjmp/longjmp` crash-exit slots in parser state to abort catastrophic branch parsing after too many errors.
- Depends on priority metadata stored in node info records for operator parsing.

## Integration points
- Consumes parse trees produced by the scanner and top-down parser/bracket checker.
- Produces the normalized syntax tree that later mode construction, semantic analysis, and lowering phases depend on.
- Uses symbol-table extraction before and during parsing so declarers, operators, labels, and module revelations are visible within the Mailloux-style phrase scope.
- Its attribute vocabulary must stay synchronized with `a68-parser-attrs.def`, and its clause/declarer output shapes are consumed by `a68-parser-modes.cc`.

## Risks
- The parser is highly order-sensitive. Small changes in reduction ordering can change parse shape, precedence, or error recovery behavior.
- `reduce_branch` multiplexes many contexts through one routine; incorrect `expect` selection can silently misparse a subtree.
- Error recovery intentionally fabricates subtree kinds. This reduces cascaded errors but can also mask the true origin of malformed phrases.
- The file encodes a large amount of grammar knowledge manually, including special handling for format strings, loops, and module texts, so maintenance burden is high.
- Operator priority handling reports undeclared-priority operators only when they reduce at priority zero; that makes correctness dependent on earlier declaration extraction.

## Test/build signals
- Build signal is successful compilation of this large translation unit with all attribute names, helper macros, and parser-state fields available.
- Runtime signals include:
  - complete reduction of packet roots to `PACKET`,
  - stable parse-tree dumps,
  - sensible error recovery with capped diagnostics (`MAX_ERRORS`),
  - correct precedence/associativity for formulas and assignations.
- High-value regression coverage would include module packets, nested clauses, operator declarations/priorities, format text parsing, malformed separators, and goto-less label jumps.
