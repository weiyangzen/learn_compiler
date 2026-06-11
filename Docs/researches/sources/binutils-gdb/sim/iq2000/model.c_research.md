# Research: sources/binutils-gdb/sim/iq2000/model.c

Source group: `group-000618-c66c546423f2`
Grouped report: `Docs/researches/groups/group-000618-c66c546423f2_research.md`

## `sources/binutils-gdb/sim/iq2000/model.c`
- Purpose: generated profiling/model support for `iq2000bf`, plus machine registration and CPU initialization.
- Key symbols: under `WITH_PROFILE_MODEL_P`, one `model_iq2000_*` function per instruction computes cycles by calling `iq2000bf_model_iq2000_u_exec`; `iq2000_timing[]` binds instruction IDs to model handlers and unit timing; `iq2000_model_init`, `iq2000_init_cpu`, and `iq2000_mach` register hooks, engine functions, instruction metadata access, and machine properties.
- Dependencies/integration: depends on `sim-main.h`, generated enums/types, and hand-written helpers from `iq2000.c`; `iq2000_mach` is referenced by `arch.c`.
- Risks: profiling model is intentionally simplistic, with nearly every instruction mapped to the same single execution unit and latency; much of the complexity is boilerplate generation, so semantic correctness lives elsewhere.
- Study notes: split this file mentally into two halves: profiling/timing tables and machine/bootstrap registration. The latter is the key integration point for the whole simulator target.
