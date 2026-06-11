# Research: sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Makefile

Source group: `group-000476-b85bd1f9610c`
Grouped report: `Docs/researches/groups/group-000476-b85bd1f9610c_research.md`

## `sources/binutils-gdb/gprofng/testsuite/gprofng.display/jsynprog/Makefile`
- Purpose: builds the mixed Java/JNI `jsynprog` test workload and wraps it as a collectable experiment target.
- Important symbols/config: `TARGETS = libcloop.so jsynprog.class`, JNI C++ source list, Java source list, inclusion of shared testsuite skeleton `../../lib/Makefile.skel`.
- Dependencies: external variables from `Makefile.skel` such as `CC`, `JAVAC`, `COLLECT`, `jdk_inc`, `SHAREDOPT`.
- Integration role: compiles the JNI shared library and Java classes, then runs `$(COLLECT)` on `jsynprog` to generate a profiling experiment directory.
- Risks: JNI header generation is assumed to already exist (`jsynprog.h` is in `HDRS` but no rule regenerates it); shared-library naming and JVM include flags rely on surrounding harness configuration.
- Study notes: the experiment target removes any preexisting experiment directory before recollecting.
