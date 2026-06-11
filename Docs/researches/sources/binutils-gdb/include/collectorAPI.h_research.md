# Research: sources/binutils-gdb/include/collectorAPI.h

Source group: `group-000479-709279ccb789`
Grouped report: `Docs/researches/groups/group-000479-709279ccb789_research.md`

## `sources/binutils-gdb/include/collectorAPI.h`
- Purpose: public user-callable API header for `libcollector`, exposing experiment sampling/control and dynamic function/module registration.
- Important symbols/configuration: lifecycle/control functions `collector_sample`, `collector_pause`, `collector_resume`, per-thread controls using `pthread_t`, `collector_terminate_expt`; source-line mapping struct `Lineno`; dynamic code hooks `collector_func_load`/`collector_func_unload`; optional module hooks behind `NEED_COLLECTOR_MODULE`.
- Dependencies: includes `<pthread.h>` and uses C/C++ linkage guards.
- Integration role: stable frontend API for instrumented programs or runtimes to notify collector tooling about samples, suspension, dynamically loaded functions, and optionally modules.
- Risks: API exposes raw pointers (`void *vaddr`) and sizes, so caller/runtime agreement on code ranges and line-table lifetimes matters; per-thread control requires valid thread IDs; optional module API changes surface area based on compile-time macro.
- Study notes: this header is deliberately thin: no ownership rules are encoded in types, so implementation/consumer contracts around address validity and `Lineno *lntable` lifetime are the main things to verify elsewhere.
