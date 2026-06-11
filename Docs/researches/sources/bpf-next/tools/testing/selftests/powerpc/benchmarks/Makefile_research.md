# Research: sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/Makefile

Source group: `group-004659-744f079f9a96`
Grouped report: `Docs/researches/groups/group-004659-744f079f9a96_research.md`

## `sources/bpf-next/tools/testing/selftests/powerpc/benchmarks/Makefile`
Purpose: build several microbenchmarks plus a no-startup `exec_target`. Important configuration is `CFLAGS += -O2`, per-target `LDLIBS` for pthread usage, Altivec/VSX ABI flags for `context_switch`, and `-nostartfiles` for `exec_target`. Integration is with the shared harness for normal binaries, while `exec_target` is a bare helper binary used only by the fork benchmark.
