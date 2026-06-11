# Research: sources/binutils-gdb/sim/iq2000/local.mk

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/local.mk`
- Purpose: Automake fragment for building the IQ2000 simulator archive, runner, and generated sources.
- Key configuration: `libsim.a` aggregates common sim objects plus generated `arch.o`, `cpu.o`, `decode.o`, `sem.o`, `model.o`, and generated main-loop files; `stamp-mloop` invokes `$(CGEN_GEN_MLOOP)` with `-mono -fast -pbb -switch sem-switch.c -cpu iq2000bf`; `cgen-arch` and `cgen-cpu-decode` regenerate checked-in generated sources when CGEN maintenance is enabled.
- Dependencies/integration: tightly couples this target to CGEN-generated artifacts and simulator common infrastructure; `run` links `nrun.o` against `libsim.a`.
- Risks/study notes: generated files are source-controlled outputs, not purely build-dir temporaries; dependency tracking explicitly lists generated headers to keep Automake honest.
