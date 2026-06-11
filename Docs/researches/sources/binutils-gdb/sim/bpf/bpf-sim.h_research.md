# Research: sources/binutils-gdb/sim/bpf/bpf-sim.h

Source group: `group-000598-ad0dd5c8976c`
Grouped report: `Docs/researches/groups/group-000598-ad0dd5c8976c_research.md`

## `sources/binutils-gdb/sim/bpf/bpf-sim.h`
- Purpose: target-private simulator state header.
- Important symbols/config: defines empty `struct bpf_sim_state` and accessor macro `BPF_SIM_STATE(sd)`.
- Dependencies/integration: intended to hang BPF-specific per-simulator data off `STATE_ARCH_DATA(sd)` allocated by `sim_state_alloc_extra`.
- Risks: struct is empty, so current BPF implementation stores real machine state in globals instead of simulator state; that limits extensibility and multi-instance safety.
- Study notes: likely a placeholder for future migration away from file-scope globals.
