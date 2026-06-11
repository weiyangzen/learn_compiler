# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Routine.java

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Routine.java`
- Purpose: main synthetic Java workload class covering arithmetic loops, inner classes, allocation, recursion, array/vector ops, and syscall-heavy behavior.
- Important symbols/config: methods `add_int`, `add_double`, `has_inner_class`, `memalloc`, `recurse`, `recursedeep`, `bounce`, `array_op`, `vector_op`, `sys_op`; all use `jsynprog.Timer()`/`testtime` for duration-controlled execution.
- Dependencies: `jsynprog` static JNI timer API and standard Java collections.
- Integration role: provides varied profiling signatures for display tests: deep stacks, indirect recursion, GC pressure, system time, and collection operations.
- Risks: uses deprecated boxing patterns (`new Integer(...)`, `new Double(...)`); `vector_op` destructively removes elements and can fail if scaled beyond vector size assumptions; timing is wall-clock-based through JNI.
- Study notes: `memalloc` intentionally allocates aggressively without storing object arrays long-term, likely to provoke GC rather than model business logic.
