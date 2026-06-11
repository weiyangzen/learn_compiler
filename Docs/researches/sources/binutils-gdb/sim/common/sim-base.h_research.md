# Research: sources/binutils-gdb/sim/common/sim-base.h

Source group: `group-000600-fbec077559ec`
Grouped report: `Docs/researches/groups/group-000600-fbec077559ec_research.md`

## `sources/binutils-gdb/sim/common/sim-base.h`
- Purpose: central pseudo-baseclass for simulator-wide state (`struct sim_state`) and shared subsystem wiring.
- Important symbols: `sim_cia`/`CIA_ADDR` conventions, `struct sim_state`, accessor macros like `STATE_CPU`, `STATE_CORE`, `STATE_ENGINE`, and allocation APIs `sim_state_alloc_extra` / `sim_state_free`.
- Dependencies/integration: must be included after target code defines any nontrivial `sim_cia`; pulls in most common subsystems (`sim-core`, `sim-events`, `sim-engine`, `sim-cpu`, tracing, profiling, watchpoints, etc.).
- Risks: this is a large shared struct with many macro accessors, so layout/initialization order matters; `STATE_CPU` collapses to CPU 0 when `WITH_SMP` is off; `magic` is a manual corruption check, not automatic safety.
- Study notes: target ports embed this by placing `sim_cpu_base`-style state inside their CPU structs and using `arch_data` / `STATE_ARCH_DATA` for target-specific extensions.
