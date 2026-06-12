# Research: sources/bison/src/reduce.c

Purpose
- Implements grammar reduction for Bison by identifying useless nonterminals, useless productions, and inaccessible symbols, then rewriting in-memory grammar tables to drop or reorder dead entries.

Important APIs/Data Structures
- Uses four file-global bitsets: `N` for nonterminals with non-empty languages, `P` for useful productions, `V` for reachable symbols, and `V1` for tokens referenced only by `%prec`.
- Exposes `reduce_grammar`, `reduce_output`, `reduce_token_unused_in_grammar`, `reduce_nonterminal_useless_in_grammar`, and `reduce_free`.
- Publishes `nterm_map`, `nuseless_nonterminals`, and `nuseless_productions` for later consumers.

Control Flow
- `reduce_grammar` allocates the working bitsets, computes productive nonterminals with `useless_nonterminals`, computes accessibility with `inaccessable_symbols`, then conditionally rewrites symbol and rule tables.
- `useless_nonterminals` iterates to a fixed point: a rule becomes useful when every RHS nonterminal is already in `N`, which also adds its LHS to `N`.
- `inaccessable_symbols` starts from the accept symbol, propagates reachable productions and symbols through useful rules only, then derives useless counts and suppresses `%prec`-only token warnings through `V1`.
- `nonterminals_reduce` renumbers useful nonterminals first, updates `symbols`, rewrites RHS item numbers, and shrinks `nsyms` and `nnterms`.
- `reduce_grammar_tables` marks useless rules, stably moves useful rules to the front, rewrites rule markers inside `ritem`, and reduces `nrules` and `nritems`.

Dependencies
- Relies on grammar globals from `gram.h` and `reader.h`, including `rules`, `symbols`, `ritem`, `nrules`, `nsyms`, `nnterms`, `ntokens`, `start_symbols`, and special symbols such as `acceptsymbol`, `eoftoken`, `errtoken`, and `undeftoken`.
- Uses diagnostics from `complain.h`, output/report helpers from `files.h` and `print-xml.h`, and tracing flags from `getargs.h`.
- Uses the generic bitset API heavily.

Integration Points
- Rewrites shared grammar state in place, so later table generation and reports see the reduced numbering and shortened rule arrays.
- `reduce_output` feeds `.output` style reporting with lists of useless nonterminals, unused terminals, and useless rules.
- The token/nonterminal query helpers let other modules decide whether to suppress warnings or annotate reports after reduction.

Risks
- The module mutates global numbering for rules and nonterminals; callers that cache old numbers across `reduce_grammar` will become invalid.
- Start symbols that derive no sentence cause an immediate `exit(EXIT_FAILURE)`, so this phase is both an optimizer and a hard validator.
- The function name `inaccessable_symbols` is misspelled, which is harmless internally but a maintenance smell.

Test/Build Signals
- Built as ordinary C and depends on `bitset` plus many parser-core globals, so link failures will surface quickly if the grammar subsystem contract changes.
- Warning/report behavior is observable through `.output` generation and stderr complaints, especially around useless grammar pieces and start-symbol failures.
