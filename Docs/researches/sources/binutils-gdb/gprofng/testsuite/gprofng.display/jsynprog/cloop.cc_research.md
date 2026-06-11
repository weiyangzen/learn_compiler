# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/cloop.cc

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/cloop.cc`
- Purpose: JNI native side for `jsynprog`, exposing timers and Java/C call-chain workloads.
- Important symbols/config: native exports `Java_jsynprog_Timer`, `cTimer`, `computeSet`, `JavaJavaC`, `JavaCC`, `JavaCJava`, `isJVMPI`; global `testtime`; helper `cfunc`.
- Dependencies: JNI, external `gethrtime/gethrvtime` from `mttest/gethrtime.c`, generated header `jsynprog.h`.
- Integration role: supplies high-resolution timing to Java and creates Java->C, Java->C->C, and Java->C->Java transitions for profiler validation.
- Risks: mixed JNI signature declarations use plain `int` for some parameters instead of `jint`; debug `fprintf` calls can perturb timing/output; `JavaCJava` depends on exact lookup of static `javafunc(I)I`.
- Study notes: `computeSet()` reads `SP_COLLECTOR_TEST_TIMER` and normalizes it to nanoseconds, which controls most loop durations across the Java test.
