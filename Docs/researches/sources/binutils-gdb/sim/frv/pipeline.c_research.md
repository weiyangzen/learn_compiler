# Research: sources/binutils-gdb/sim/frv/pipeline.c

Source group: `group-000613-1f437af9bb5d`
Grouped report: `Docs/researches/groups/group-000613-1f437af9bb5d_research.md`

## `sources/binutils-gdb/sim/frv/pipeline.c`
- Purpose: per-instruction VLIW setup hook that normalizes processor status before an instruction enters its assigned FRV slot.
- Important symbols: global `insns_in_slot[UNIT_NUM_UNITS]` tracks slot usage; `frv_vliw_setup_insn` clears `frv_interrupt_state.ne_index`, inspects the pending slot via `CPU_VLIW(current_cpu)`, and updates FSR/MSR side effects based on instruction class.
- Behavior: first floating-point instruction in a VLIW clears `FSR0.FTT`; media instructions clear `MSR0` or `MSR1` overflow/SIE bits unless `CGEN_INSN_PRESERVE_OVF` is set; `COUNT_INSNS_IN_SLOT` records slot occupancy.
- Dependencies/integration: relies on classification helpers/macros from the FRV simulator core (`frv_is_float_insn`, `frv_is_media_insn`, `frv_is_float_major`, `GET_FSR`, `SET_FSR_FTT`, `GET_MSR`, `SET_MSR`, unit IDs like `UNIT_FM0`).
- Risks: correctness depends on `vliw->next_slot - 1` always being valid and `current_vliw` already populated; side effects are heavily macro-driven and implicit, so slot numbering mismatches would be hard to diagnose.
- Study notes: this file is short but central for architectural status-bit hygiene across bundled VLIW issue groups; pair it with instruction decode metadata and VLIW scheduling structures in `sim-main.h`.
