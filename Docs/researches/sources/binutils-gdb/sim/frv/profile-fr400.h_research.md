# Research: sources/binutils-gdb/sim/frv/profile-fr400.h

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr400.h`
- Purpose: minimal public interface for the FR400 profiling model.
- Important symbols: declares `fr400_model_insn_before`, `fr400_model_insn_after`, and reset helpers for GR/FR/ACC flags.
- Dependencies/integration: included by FR400 and FR450 model code; assumes `SIM_CPU` and `INT` are already visible from surrounding simulator headers.
- Risks: no include of `sim-main.h` here, so it is intentionally lightweight but dependent on include order.
- Study notes: this header exposes only lifecycle/reset entry points; the actual per-unit model surface appears to be provided implicitly elsewhere via generated/central declarations.
