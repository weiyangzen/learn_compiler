# Research: sources/binutils-gdb/sim/cris/local.mk

Source group: `group-000606-f1ae2e8a2494`
Grouped report: `Docs/researches/groups/group-000606-f1ae2e8a2494_research.md`

## `sources/binutils-gdb/sim/cris/local.mk`
- Purpose: Automake fragment for building the CRIS simulator, including generated CGEN decode/model files, simulator hardware devices, run binaries, and test support.
- Important configuration: suppresses known CGEN warnings on `mloopv10f.o`/`mloopv32f.o`; adds `rv`, `cris`, and `cris_900000xx` to `%C%_SIM_EXTRA_HW_DEVICES`; includes generated decode/model/main-loop objects for both `crisv10f` and `crisv32f`.
- Build graph: `%C%_libsim_a_LIBADD` pulls in common simulator objects, CGEN runtime helpers, CRIS CPU/decode/model objects, and hardware device objects. `%D%/hw-config.h` is a prerequisite for all library objects and link additions.
- Codegen integration: `stamp-mloop-v10f` and `stamp-mloop-v32f` generate `mloopv10f.c`/`mloopv32f.c` and `engv10.h`/`engv32.h` via `$(CGEN_GEN_MLOOP)` using `mloop.in`. `cgen-cpu-decode-v10f` and `cgen-cpu-decode-v32f` generate CPU, decode, model, and semantic switch files via `$(CGEN_GEN_CPU_DECODE)`.
- Dependencies: Automake variables from the surrounding simulator build (`SIM_NEW_COMMON_OBJS`, `SIM_HW_DEVICES`, `CGEN_GEN_ARCH`, `CGEN_GEN_CPU_DECODE`, `CGEN_CPU_SEMSW`, `move-if-change`, `genmloop.sh`).
- Integration role: this file is the wiring between handwritten CRIS support code and generated CGEN artifacts. It also defines the `run` utility and `rvdummy` test helper.
- Risks: generated sources and headers are central; stale generation or `--disable-cgen-maint` workflows can easily create mismatches. The comments call out unresolved CGEN and “mono” issues, so some build behavior is knowingly fragile.
