# Research: sources/binutils-gdb/sim/frv/local.mk

Source group: `group-000612-4a3475ae4c9b`
Grouped report: `Docs/researches/groups/group-000612-4a3475ae4c9b_research.md`

## `sources/binutils-gdb/sim/frv/local.mk`
Automake fragment for building the FR-V simulator and generating CGEN-derived sources. It assembles `libsim.a`, defines generated-source dependencies, wires in common simulator objects and device objects, builds the `run` helper, and specifies the commands that generate `arch.[ch]`, `cpu.h`, `sem.c`, `model.c`, `decode.[ch]`, `mloop.c`, and `eng.h`.

Important configuration is in `%C%_libsim_a_LIBADD`, which shows the integration surface: generated CGEN runtime pieces, FR-V core sources (`frv.o`, `interrupts.o`, `memory.o`, profiling/reset/traps/pipeline code), and hardware device support. The `stamp-mloop` rule invokes `$(CGEN_GEN_MLOOP)` with `-mono -scache -parallel-generic-write -parallel-only -cpu frvbf`, which explains the generated parallel VLIW writeback loop design. The `cgen-cpu-decode` rule explicitly targets machines `frv,fr550,fr500,fr450,fr400,tomcat,simple` with profiling and parallel-write options enabled.

Dependencies are Automake variables, CGEN generator scripts, and common simulator build products. Integration role is to guarantee the generated/manual source split stays consistent and to expose which files are source-of-truth versus generated outputs. Risks are mostly build/regeneration related: stale generated files, mismatch between generator flags and hand-written support code, and dependence on `modules.c` scanning behavior. Study note: this file explains why `decode.h` and `mloop.c` look machine-generated and what feature flags shaped them.
