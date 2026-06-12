# Research: sources/gcc/gcc/testsuite/gcc.dg/simulate-thread/speculative-store.c

## Purpose
This file tests that speculative store movement out of a loop doesn't happen.  This is disallowed when -fno-allow-store-data-races. Uses the simulate-thread harness to expose atomicity and speculative-store bugs that only appear under hostile instruction-by-instruction interleaving.

## Important APIs/Data Structures
Defined functions: simulate_thread_other_threads, simulate_thread_step_verify, simulate_thread_final_verify, test. Headers pulled in: stdio.h, simulate-thread.h. Relevant file-scope state includes int global = 100.

## Control Flow
Control flow exists only to shape compiler, assembler, or linker behavior; the test signal comes from diagnostics, dumps, or link-time properties rather than an end-to-end runtime result. The visible shape includes loop constructs (1 for) and 1 conditional checks.

## Dependencies
Direct textual dependencies are stdio.h, simulate-thread.h. The file must satisfy the simulate-thread callback contract by providing hostile-thread hooks and finishing through `simulate_thread_done()`.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
These cases are sensitive to narrow race windows, so a backend that widens accesses, reorders stores, or loses atomicity may only fail here.

## Test/Build Signals
dg-do expects `link`. Key options: `-fno-allow-store-data-races`. Observed test signals include `simulate-thread`.
