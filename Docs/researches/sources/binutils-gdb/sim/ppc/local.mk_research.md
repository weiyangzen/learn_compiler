# Research: sources/binutils-gdb/sim/ppc/local.mk

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/local.mk`
- Purpose: Automake fragment defining how the PPC simulator, generator (`igen`), generated files, device tables, and helper tools are built.
- Important symbols/configuration: `AM_CPPFLAGS_%C%` assembles feature macros; `%C%_libsim_a_LIBADD` lists core/runtime objects; `%C%_libigen_a_*` and `%C%_igen_*` build the generator; `PPC_IGEN_RUN` disables ASan leak detection for `igen`; `stamp-igen`, `stamp-hw`, and `stamp-pk` synthesize generated sources/headers.
- Dependencies: ties together source lists, generated outputs, `@sim_ppc_*@` configure substitutions, and build-vs-host compiler separation (`COMPILE_FOR_BUILD`, `LINK_FOR_BUILD`).
- Integration role: the build orchestration hub for this directory, including code generation from `.igen` tables and auto-generated hardware/package descriptor aggregation.
- Risks/study notes: generated files are first-class build artifacts and many runtime sources depend on them; understanding `stamp-igen` is key to tracing where `icache.c`, `semantics.c`, `idecode.c`, etc. come from.
