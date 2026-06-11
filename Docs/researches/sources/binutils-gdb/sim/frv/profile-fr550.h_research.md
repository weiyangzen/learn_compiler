# Research: sources/binutils-gdb/sim/frv/profile-fr550.h

Source group: `group-000614-5b3303acbd59`
Grouped report: `Docs/researches/groups/group-000614-5b3303acbd59_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr550.h`
Purpose: model-specific profiling hook declarations for the FR550 variant of the FRV simulator. This header is a thin dispatch boundary so generic profiling code can call FR550-specific pre/post instruction modeling without depending on implementation details here.

- Important symbols:
  - `fr550_model_insn_before(SIM_CPU *, int)`: per-instruction setup hook, matching the generic profiling pipeline’s “before” phase.
  - `fr550_model_insn_after(SIM_CPU *, int, int)`: per-instruction completion hook, taking `last_p`/group-end style state plus computed cycle count.
- Dependencies:
  - Relies on `SIM_CPU` being defined before inclusion; this is a narrow declaration header rather than a self-contained API surface.
- Integration role:
  - Included by [`profile.c`] to extend machine-independent profiling with FR550-specific behavior selected via `bfd_mach_fr550`.
- Risks:
  - No local include of the type definitions means include order matters.
  - Header only proves the hook contract exists; behavior and invariants must be studied in the corresponding implementation, which is not visible here.
- Study notes:
  - Treat this as part of a polymorphic dispatch family alongside `profile-fr400.h` and `profile-fr500.h`.
  - The `before/after` signature symmetry is important when tracing VLIW group lifecycle through the generic profiler.
