# Research: sources/bpf-next/tools/perf/tests/shell/test_java_symbol.sh

Source group: `group-004540-0752392816f1`
Grouped report: `Docs/researches/groups/group-004540-0752392816f1_research.md`

## `sources/bpf-next/tools/perf/tests/shell/test_java_symbol.sh`
Validates Java/JIT symbolization through `libperf-jvmti.so`. It requires `jshell`, locates the JVMTI library across several candidate paths, records a recursive Fibonacci snippet under `perf record -k 1`, injects Java symbols with `perf inject -j`, and checks `perf report` for `Interpreter` or `jdk.internal...` symbols. Dependencies are JDK, JVMTI support in perf packaging, and `perf inject -j`. Integration role is end-to-end symbolization coverage for managed/JITed Java code. Risk: library discovery is packaging-dependent and uses many hardcoded fallback locations.
