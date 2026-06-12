# Research: sources/gcc/gcc/testsuite/gcc.dg/simulate-thread/subfields.c

## Purpose
This test verifies that data races aren't introduced by structure subfield stores. Uses the simulate-thread harness to expose atomicity and speculative-store bugs that only appear under hostile instruction-by-instruction interleaving.

## Important APIs/Data Structures
Defined functions: simulate_thread_other_threads, simulate_thread_step_verify, simulate_thread_final_verify, main. Named aggregates struct test_struct. Headers pulled in: stdio.h, simulate-thread.h. Relevant file-scope state includes static int global = 0.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes 4 conditional checks.

## Dependencies
Direct textual dependencies are stdio.h, simulate-thread.h. The file must satisfy the simulate-thread callback contract by providing hostile-thread hooks and finishing through `simulate_thread_done()`.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
These cases are sensitive to narrow race windows, so a backend that widens accesses, reorders stores, or loses atomicity may only fail here.

## Test/Build Signals
dg-do expects `link`. Observed test signals include `simulate-thread`.
