# Research: sources/binutils-gdb/sim/m32c/local.mk

Source group: `group-000620-0ff037925b66`
Grouped report: `Docs/researches/groups/group-000620-0ff037925b66_research.md`

## `sources/binutils-gdb/sim/m32c/local.mk`
Automake fragment for building the M32C simulator and its code generator. It enables `-DTIMER_A`, assembles `libsim.a` from hand-written sources plus generated `m32c.c`/`r8c.c`, builds a standalone `run` binary, and defines special rules for the build-time `opc2c` generator using host/build toolchains. Important detail: `opc2c` leak detection is disabled under ASan (`ASAN_OPTIONS=detect_leaks=0`) because the generator intentionally leaks. Study note: ABI-relevant decode sources are generated artifacts, so build reproducibility depends on these rules.
