# Research: sources/gcc/gcc/testsuite/gcc.dg/simulate-thread/speculative-store-4.c

## Purpose
PR 54139. Uses the simulate-thread harness to expose atomicity and speculative-store bugs that only appear under hostile instruction-by-instruction interleaving.

## Important APIs/Data Structures
Defined functions: main, simulate_thread_other_threads, simulate_thread_step_verify, simulate_thread_final_verify. Headers pulled in: stdio.h, stdlib.h, simulate-thread.h. Relevant file-scope state includes int g_13=1, insns=1.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (2 for) and 1 conditional checks.

## Dependencies
Direct textual dependencies are stdio.h, stdlib.h, simulate-thread.h. The file must satisfy the simulate-thread callback contract by providing hostile-thread hooks and finishing through `simulate_thread_done()`.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
These cases are sensitive to narrow race windows, so a backend that widens accesses, reorders stores, or loses atomicity may only fail here.

## Test/Build Signals
dg-do expects `link`. Key options: `-fno-allow-store-data-races`. Observed test signals include `simulate-thread`.
