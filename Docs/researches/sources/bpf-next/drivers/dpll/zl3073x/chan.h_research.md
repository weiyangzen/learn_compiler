# Research: sources/bpf-next/drivers/dpll/zl3073x/chan.h

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/chan.h`
Purpose: channel-state data model plus bitfield accessors for mode, selected reference, priorities, lock state, and refsel status. Important symbols: `struct zl3073x_chan` with `cfg` and `stat` groups, and helpers like `zl3073x_chan_mode_get/set()`, `zl3073x_chan_ref_prio_get/set()`, `zl3073x_chan_lock_state_get()`. Integration/risk: these inline accessors encode hardware register layout from `regs.h`; if register definitions change, every higher-level DPLL mode/priority/state decision changes with them.
