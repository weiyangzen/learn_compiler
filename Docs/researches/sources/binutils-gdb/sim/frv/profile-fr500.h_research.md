# Research: sources/binutils-gdb/sim/frv/profile-fr500.h

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/profile-fr500.h`
- Purpose: public declarations for FR500 profiling lifecycle and reset helpers.
- Important symbols: `fr500_model_insn_before`, `fr500_model_insn_after`, `fr500_reset_fr_flags`, `fr500_reset_cc_flags`.
- Dependencies/integration: consumed by FR500-family code; like the FR400 header, it relies on prior visibility of `SIM_CPU`/`INT`.
- Risks: minimal surface means most callable FR500 unit handlers must be declared elsewhere; readers should not assume this header is the full FR500 API.
- Study notes: useful mainly for understanding which per-VLIW hooks and state-reset entry points external code is expected to call directly.
