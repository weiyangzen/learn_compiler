# Research: sources/bison/src/closure.c

- Purpose: Computes closure sets for LR items by precomputing `FIRSTS` and `FDERIVES` matrices and then using them to expand state cores efficiently.
- Important APIs/data structures: Globals `itemset`, `nitemset`; internal `ruleset`, `fderives`, `firsts`; helpers `set_firsts`, `set_fderives`, `closure_print`, `print_firsts`, `print_fderives`; exported `closure_new`, `closure`, `closure_free`.
- Control flow: Initialization allocates `itemset`, creates a rule bitset, and builds `FIRSTS` then `FDERIVES`; each `closure` call marks derivable rules for every variable after a dot in the core, merges those derived rule-start items with the sorted core, and leaves the combined sorted result in global output buffers.
- Dependencies: Generic bitset and bitset-vector libraries, `derives.h`, `getargs.h` for trace flags, `gram.h`, `reader.h`, and `symtab.h`.
- Integration points: Consumes the `derives` table and global grammar arrays like `ritem`, `rules`, `symbols`, `ntokens`, and `nsyms`, and feeds LR automaton generation with expanded item sets.
- Risks: The algorithm relies on global mutable caches and sorted item ordering; `closure_free` releases `fderives` but not `firsts` because `set_fderives` already frees it, so lifecycle changes would be easy to break.
- Test/build signals: `trace_closure` and `trace_sets` expose detailed dumps of inputs, outputs, and matrix closures; internal comments tie the algorithm to specific grammar invariants.
