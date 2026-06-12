# Research: sources/gcc/gcc/testsuite/gcc.dg/vect/vect-early-break_122-pr114239.c

## Purpose
This GCC vector testsuite file exercises early-break vectorization in `tree-vect`.

## Important APIs/data structures
Defined functions: ip4_clrbit, trie_match_next_longest_ip4, net_roa_check_ip4_trie_tab. Key data structures: typedefs pxlen.

## Control flow
Execution centers on ip4_clrbit, trie_match_next_longest_ip4, net_roa_check_ip4_trie_tab. The file contains 1 `for` loop; representative headers are int _n = trie_match_longest_ip4(&px0. There are 1 explicit conditional branch, which is relevant to if-conversion and masked-operation coverage.

## Dependencies
Target prerequisites: vect_early_break. Compilation depends on test harness options such as vect_early_break, -std=gnu17. DejaGnu action mode: compile.

## Integration points
The file integrates with GCC's `gcc.dg/vect` harness as a focused regression for early-break vectorization. Non-trivial helper call sites include ip4_clrbit, fib_get_chain, trie_match_longest_ip4, trie_match_next_longest_ip4, net_roa_check_ip4_trie_tab.

## Risks
Pointer alias reasoning matters here, so conservative dependence analysis can change the expected optimization outcome.

## Test/build signals
Primary harness mode is `compile`.
