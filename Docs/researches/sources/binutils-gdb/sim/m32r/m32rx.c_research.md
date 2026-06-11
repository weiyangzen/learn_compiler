# Research: sources/binutils-gdb/sim/m32r/m32rx.c

Source group: `group-000622-08ee947958c3`
Grouped report: `Docs/researches/groups/group-000622-08ee947958c3_research.md`

## `sources/binutils-gdb/sim/m32r/m32rx.c`
Purpose: handwritten support for the `m32rxf` core, analogous to `m32r2.c`.

Important symbols/configuration: `m32rxf_fetch_register`/`store_register` reuse base-core implementations. `m32rxf_h_cr_get_handler`/`_set_handler` and PSW handlers duplicate base behavior. `m32rxf_h_accums_get_handler`/`_set_handler` expose dual-accumulator access. Profiling hooks provide `m32rxf_model_m32rx_u_*` callbacks required by generated `decodex`/`modelx` code.

Dependencies: shared simulator/CGEN headers and `m32r-sim.h`.

Integration role: this file fills the handwritten extension points for the m32rx generated pipeline: debugger register access, architectural special-register policy, and profiling model callbacks.

Risks: same duplication/drift risk as `m32r2.c`. Accumulator-index handling is again marked as a quick hack. Profiling load/store callbacks are lighter than base `m32r.c` equivalents and do not visibly model source-register load stalls for loads/stores, which may skew timing/profile behavior.

Study notes: this file matters because `decodex.h` declares the exact `m32rxf_model_m32rx_u_*` symbols consumed by generated timing tables; this is the handwritten half of that contract.
