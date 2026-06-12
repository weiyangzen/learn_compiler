# Research: sources/gcc/gcc/algol68/a68-parser-moids-check.cc

## Purpose

`a68-parser-moids-check.cc` is the Algol 68 parser's main mode-checking pass. It walks the parse tree after syntax and tag binding, determines the mode yielded by each unit, validates context-sensitive coercibility rules, resolves operators and calls, balances serial and case constructs, and stores semantic annotations back on parse nodes. The file is effectively the phase that turns a syntactically valid tree into a typed tree.

## Important APIs and Data Structures

`a68_mode_checker(NODE_T *)` is the phase entry point. It distinguishes `PARTICULAR_PROGRAM` from `PRELUDE_PACKET`, initializes the top-level expected context, and delegates to enclosed-clause or module walkers.

The dominant data structure is `SOID_T`, which pairs a required sort/context strength (`SOFT`, `WEAK`, `MEEK`, `FIRM`, `STRONG`) with a candidate `MOID_T *` and some provenance. Most helpers accept an expected `SOID_T *x` and compute a yielded `SOID_T *y`.

Key helpers include:

- `mode_check_unit`, `mode_check_enclosed`, and `mode_check_formula`: the central recursive dispatchers for expressions and clauses.
- `mode_check_serial`, `mode_check_serial_units`, `mode_check_conditional`, `mode_check_int_case`, and `mode_check_united_case`: compute balanced result modes for multi-branch constructs.
- `find_operator`, `search_table_chain_for_operator`, and `search_table_for_operator`: resolve monadic and dyadic operators against lexical tables and the standard environment.
- `mode_check_call`, `mode_check_slice`, `mode_check_selection`, and `mode_check_specification`: disambiguate primary constructs that may denote calls, slices, or field selections.
- `mode_check_argument_list` and `mode_check_argument_list_2`: gather actual argument modes and also synthesize partial-application metadata.

The file mutates parse nodes heavily via `MOID(p)`, `TAX(p)`, `ATTRIBUTE(p)`, `NODE_PACK(...)`, and `GINFO(p)` fields such as `PARTIAL_PROC` and `PARTIAL_LOCALE`.

## Control Flow

The phase starts in `a68_mode_checker`. For particular programs it creates a strong-void context and calls `mode_check_enclosed` on the packet body, then stores the resulting mode on the packet node. Prelude packets are handled by `mode_check_module_declaration` and `mode_check_module_text`, which only check serial contents in module parts.

Most tree traversal funnels through `mode_check_unit`. That dispatcher strips wrapper nonterminals, then branches by semantic construct:

- denotations and identifiers return existing `MOID` information,
- enclosed clauses recurse into clause-specific handlers,
- formulas resolve operators and operand modes,
- calls/slices/selectors compute specialized result modes,
- declarations and routine texts validate declared result types,
- jumps, assertions, assignations, relations, and boolean operators enforce construct-specific rules.

Serial constructs are checked in two stages. `mode_check_serial` visits declarations and units, passing `STRONG VOID` to non-terminal units and the caller's expected context to the terminal position. The resulting `SOID_T` list is then balanced in `mode_check_serial_units` through `a68_is_balanced` and `a68_pack_soids_in_moid`.

Operator handling is a separate semantic path. `mode_check_formula` first types left and right operands, normalizes them with `a68_determine_unique_mode`, then uses `find_operator` to search lexical tables, standard-environment fallbacks, vector/matrix special cases, and balanced cross-term coercions. Success stores the resolved operator tag in `TAX` and propagates the operator result mode.

Case and conformity clauses first type the enquiry part, derive the allowed or implied union mode, then type every branch against that mode and finally rebalance branch results into a series mode.

## Dependencies

This file depends on the shared Algol 68 frontend runtime from `a68.h`, especially:

- mode utilities such as `a68_is_coercible_in_context`, `a68_determine_unique_mode`, `a68_get_balanced_mode`, `a68_depref_completely`, and `a68_make_united_mode`,
- parse-tree helpers such as `IS`, `SUB`, `NEXT`, `FORWARD`, `ATTRIBUTE`, and the `NODE_T`/`TAG_T`/`PACK_T`/`MOID_T` graph,
- diagnostics such as `a68_error`, `a68_warning`, `a68_cannot_coerce`, and `a68_semantic_pitfall`,
- standard-environment globals such as `A68_STANDENV`, `M_INT`, `M_BOOL`, `M_FORMAT`, `M_VOID`, `M_HIP`, and `A68_PARSER(error_tag)`.

It also depends on `options.h` for option-sensitive parsing decisions like bracket behavior and extension warnings.

## Integration Points

This file sits between earlier name/table construction and the later coercion insertion pass. Its outputs are prerequisites for `a68-parser-moids-coerce.cc`, because that later pass trusts `MOID`, `TAX`, `ATTRIBUTE`, and partial-call metadata already recorded here.

It also integrates with:

- the standard prelude built in `a68-parser-prelude.cc`, because operator and identifier resolution searches `A68_STANDENV`,
- the equivalence/coercion logic in the other moid files, because balancing and coercibility decisions are delegated to shared helpers,
- downstream lowering/codegen metadata through `LOWERER` on resolved tags and `GINFO` annotations on calls and routines.

## Risks

This file encodes most of the language's coercion policy, so small changes can cause broad semantic regressions.

- The distinction between `SAFE_DEFLEXING`, `FORCE_DEFLEXING`, `ALIAS_DEFLEXING`, and `NO_DEFLEXING` is central. Using the wrong deflexing regime silently changes assignment, parameter-passing, or union balancing behavior.
- `find_operator` contains many fallback paths into the standard environment. Changes there can alter overload selection in ways that are hard to detect from local call sites.
- The pass recovers from many errors by producing `M_ERROR` and continuing. That is good for diagnostics, but it means later helpers must tolerate partially typed trees.
- Partial application support in `mode_check_call` mutates `GINFO` and constructs synthetic proc modes. Any mismatch between argument counting and pack construction can confuse later lowering.
- Several constructs treat `M_HIP` specially as a non-value control-flow result. Mixing it into balancing or operator resolution incorrectly would mis-handle jumps and vacuous branches.

## Test/Build Signals

Useful validation signals visible from this file are:

- successful compilation of both ordinary packets and prelude packets, because the entry point has separate flows for `PARTICULAR_PROGRAM` and `PRELUDE_PACKET`,
- semantic diagnostics for operator resolution, branch balancing, assignations, selections, calls, and format text, since those are explicitly emitted here,
- regression coverage around partial application, union conformity clauses, row slicing/trimming, and formal holes, which all have special-case logic in this pass,
- end-to-end success of the coercion inserter and scope checker, because both rely on the node annotations this file produces rather than recomputing types themselves.
