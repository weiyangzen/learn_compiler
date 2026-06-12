# Research: sources/bison/src/derives.c

- Purpose: Builds the `derives` table that groups grammar rules by left-hand-side nonterminal.
- Important APIs/data structures: Internal linked `rule_list`, global `derives`, debug helper `print_derives`, and exported `derives_compute`/`derives_free`.
- Control flow: The compute phase first chains rules into per-nonterminal linked lists using a single preallocated `delts` array, then flattens those lists into one contiguous `rule **` storage block with NULL terminators for each nonterminal slice.
- Dependencies: `getargs.h` for trace flags, `gram.h`, `reader.h`, `symtab.h`, and allocation helpers from `system.h`.
- Integration points: Provides a compact grammar index used by closure computation and any other code that needs rules by LHS.
- Risks: Rule iteration runs backward to preserve final order after head insertion; the contiguous storage trick means `derives[0]` owns all flattened vectors and must remain valid until `derives_free`.
- Test/build signals: `trace_sets` triggers `print_derives`, exposing the constructed mapping for manual or golden-output verification.
