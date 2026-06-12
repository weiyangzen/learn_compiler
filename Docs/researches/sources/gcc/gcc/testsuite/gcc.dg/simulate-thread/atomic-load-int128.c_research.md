# Research: sources/gcc/gcc/testsuite/gcc.dg/simulate-thread/atomic-load-int128.c

## Purpose
Testing load for atomicity is a little trickier.  Set up the atomic value so that it changes value after every instruction is executed.  Simply alternating between 2 values wouldn't be sufficient since a load of one part, followed by the load of the second part 2 instructions later would appear to be valid.  set up a table of 16 values which change a bit in every byte of the value each time, this will give us a 16 instruction cycle before repetition kicks in, which should be sufficient to detect any issues.  Just to be sure, we also change the table cycle size during execution.  The end result is that all loads should always get one of the values from the table. Any other pattern means the load failed. Uses the simulate-thread harness to expose atomicity and speculative-store bugs that only appear under hostile instruction-by-instruction interleaving.

## Important APIs/Data Structures
Defined functions: fill_table, verify_result, simulate_thread_other_threads, simulate_thread_step_verify, simulate_thread_final_verify, main. Key compiler/runtime entry points include __atomic_load_n, __atomic_store_n. Headers pulled in: stdio.h, simulate-thread.h. Relevant file-scope state includes __int128_t ret; __int128_t value = 0; __int128_t result = 0; int table_cycle_size = 16.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (3 for) and 3 conditional checks. The file also performs stepwise verification because the interesting failures are invalid intermediate states between atomic operations.

## Dependencies
Direct textual dependencies are stdio.h, simulate-thread.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target sync_int_128_runtime } */. The file must satisfy the simulate-thread callback contract by providing hostile-thread hooks and finishing through `simulate_thread_done()`.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
These cases are sensitive to narrow race windows, so a backend that widens accesses, reorders stores, or loses atomicity may only fail here.

## Test/Build Signals
dg-do expects `link`. Key options: `-mcx16`; `-mlsx -mscq`. Observed test signals include `simulate-thread`. Target-support filters or skip/xfail rules are active for this case.
