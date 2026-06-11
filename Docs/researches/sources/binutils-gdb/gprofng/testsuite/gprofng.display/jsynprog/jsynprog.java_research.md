# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.java

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/jsynprog.java`
- Purpose: main driver for the synthetic Java/JNI profiling program and accounting log generator.
- Important symbols/config: native method declarations, global `testtime`, command-selection string, workload orchestration in `main`, accounting helpers `createAcct`, `printValue`, `recTime`, JNI loader `LoadJNILibrary`, and Java-side hot loop `javafunc`.
- Dependencies: `Routine`, `Sub_Routine`, `Launcher`, JNI library `libcloop.so`, standard IO/formatting classes.
- Integration role: central executable for the `jsynprog` display test. It selects workload subsets, records wall/CPU time per phase into `jsynprog.acct`, and exercises Java-only, JNI, recursion, allocation, and dynamic-loading paths.
- Risks: argument parsing reports `args[0]` for any unexpected argument rather than the offending token; many branches depend on substring matching in the `commands` string; library load path assumes current working directory.
- Study notes: acct output marks phases with `"X"` or `"Y"` to signal whether the checker should ignore them. `-fast` and `-slow` invert scale intuitively: `-fast` uses larger scale, presumably because timers, not iteration counts, bound runtime.
