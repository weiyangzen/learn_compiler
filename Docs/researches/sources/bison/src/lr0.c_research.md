# Research: sources/bison/src/lr0.c

## Purpose
This file constructs the LR(0) automaton from the packed grammar. It computes closures, kernels, shift/goto successor cores, reduction sets, and finally materializes the global `states` array that later LALR/IELR passes refine.

## Important APIs/Data Structures
The public entry point is `generate_states()`. Internally, `state_list` queues newly discovered states, `shift_symbol` records symbols reachable from the current closure, `redset` and `shiftset` accumulate reductions and successor states, and `kernel_base`/`kernel_size`/`kernel_items` provide per-symbol temporary storage for successor kernels.

## Control Flow
`allocate_itemsets` counts symbol occurrences across rule RHSs and slices one large `kernel_items` buffer into per-symbol regions. `generate_states()` initializes storage, seeds the start state from all `$accept` rules, and then processes queued states in discovery order. For each state it computes closure, saves reductions for completed items, derives successor kernel itemsets grouped by shifted symbol, looks up or creates successor states, and finally stores transition arrays. After traversal it frees temporary storage and writes the discovered states into the global `states` array.

## Dependencies
The implementation depends on `closure.h`, `gram.h`, `lalr.h`, `reduce.h`, `state.h`, and `symtab.h`, plus trace flags from `getargs.h`. It also assumes global grammar arrays and the state hash table API from the state subsystem.

## Integration Points
`main.c` calls `generate_states()` before `ielr()`. The resulting `states`, `final_state`, transition sets, and reductions feed LALR lookahead construction, IELR splitting, conflict resolution, graph output, and table generation.

## Risks
State construction relies on sorted item indices and exact sharing of kernel cores through hashing. The temporary kernel storage strategy is efficient but tightly coupled to symbol-occurrence counting; a mismatch between counting and use would become memory corruption. The file also assumes the initial state convention uses symbol number 0 (`$end`) as the accessor, which is subtle but global.

## Test/Build Signals
`local.mk` compiles this file into the executable. Trace output under `trace_automaton` exposes kernels, discovered states, and reductions, which are the primary debugging hooks. Successful downstream LALR/IELR, conflict solving, and table generation are strong indirect validation.
