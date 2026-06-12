# Research: sources/bison/src/gram.c

## Purpose
This file owns the concrete global storage for Bison's packed grammar representation and provides formatting, reporting, and teardown helpers around that representation. It is the implementation side of `gram.h`: once the reader and reducer have populated symbols, rules, and `ritem`, this file exposes the utilities other subsystems use to inspect or free them.

## Important APIs/Data Structures
It defines the process-global arrays and counters `ritem`, `rules`, `symbols`, `token_translations`, `nritems`, `nrules`, `nsyms`, `ntokens`, `nnterms`, `max_code`, and `required_version`. Utility APIs include `item_print`, rule usefulness predicates, `rule_lhs_print`, `rule_rhs_length`, `rule_rhs_print`, `rule_print`, `ritem_print`, `ritem_longest_rhs`, grammar report emitters, and `grammar_free`.

## Control Flow
Most functions are read-only walkers over packed arrays. `item_print` resolves the owning rule with `item_rule`, prints the LHS, then walks the RHS before and after the item position to insert the item dot. XML and text rule printers iterate `rules` and derive usefulness status from `nrules`, `nuseless_productions`, and each rule's `useful` flag. `grammar_dump` emits structured sections for tokens, nonterminals, rules, and an interpreted rules view. `grammar_free` releases packed grammar memory, then delegates symbol-table and merger cleanup.

## Dependencies
The implementation depends on diagnostics and grammar-construction subsystems through `complain.h`, `getargs.h`, `glyphs.h`, `print-xml.h`, `reader.h`, `reduce.h`, and `symtab.h`. It also uses gettext via `_()` for user-facing headings.

## Integration Points
Printing helpers feed reports, traces, XML output, and debugging output across the parser generator. `ritem_longest_rhs` is used by `lalr.c` and `ielr.c` when sizing temporary path storage. `grammar_rules_useless_report` bridges reduction/conflict results back into user diagnostics. `grammar_free` is part of the shutdown path in `main.c`.

## Risks
The representation is highly index-based and relies on sentinels such as negative rule markers in `ritem`; off-by-one mistakes would corrupt many downstream algorithms. Memory ownership is asymmetric, for example `ritem` is freed as `ritem - 1`, so allocation conventions must stay matched with the reader. The file also mixes useful and useless rules in some traversals, which is correct but easy to misuse if future callers assume only active rules are present.

## Test/Build Signals
`local.mk` compiles `src/gram.c` into the main executable. Internal verification signals come from `aver` assertions in dumps and from visible report correctness in grammar listings, XML, and trace output. The file has no standalone test harness; confidence comes from parser-generation flows that consume every exported global.
