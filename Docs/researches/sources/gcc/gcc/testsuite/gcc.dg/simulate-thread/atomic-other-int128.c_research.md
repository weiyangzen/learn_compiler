# Research: sources/gcc/gcc/testsuite/gcc.dg/simulate-thread/atomic-other-int128.c

## Purpose
xfail on loongarch64 until the new GDB versions with https://sourceware.org/pipermail/gdb-patches/2025-August/220034.html is widely used by distros. Uses the simulate-thread harness to expose atomicity and speculative-store bugs that only appear under hostile instruction-by-instruction interleaving.

## Important APIs/Data Structures
Defined functions: test_abort, simulate_thread_other_threads, simulate_thread_step_verify, simulate_thread_final_verify, main. Key compiler/runtime entry points include __atomic_exchange_n, __atomic_store_n, __atomic_fetch_add, __atomic_fetch_sub, __atomic_fetch_or, __atomic_fetch_and, __atomic_fetch_xor, __atomic_add_fetch. Headers pulled in: stdio.h, simulate-thread.h. Relevant file-scope state includes __int128_t zero = 0; __int128_t max = ~0; __int128_t changing_value = 0; __int128_t value = 0.

## Control Flow
Execution funnels through `main` and reaches the checked condition through the helper routines or direct expressions in this file. The visible shape includes loop constructs (2 for) and 15 conditional checks. The file also performs stepwise verification because the interesting failures are invalid intermediate states between atomic operations.

## Dependencies
Direct textual dependencies are stdio.h, simulate-thread.h. Target or harness constraints are encoded through directives such as /* { dg-require-effective-target sync_int_128_runtime } */; /* { dg-final { simulate-thread { xfail loongarch64-*-* } } } */. The file must satisfy the simulate-thread callback contract by providing hostile-thread hooks and finishing through `simulate_thread_done()`.

## Integration Points
Integration with the testsuite includes a post-build phase where `dg-final` checks compiler dumps or harness-produced execution results.

## Risks
These cases are sensitive to narrow race windows, so a backend that widens accesses, reorders stores, or loses atomicity may only fail here.

## Test/Build Signals
dg-do expects `link`. Key options: `-mcx16`; `-mlsx -mscq`. Observed test signals include `simulate-thread`. Target-support filters or skip/xfail rules are active for this case.
