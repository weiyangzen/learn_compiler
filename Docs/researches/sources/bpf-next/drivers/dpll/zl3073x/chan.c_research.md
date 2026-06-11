# Research: sources/bpf-next/drivers/dpll/zl3073x/chan.c

Source group: `group-001277-b8bd24544d36`
Grouped report: `Docs/researches/groups/group-001277-b8bd24544d36_research.md`

## `sources/bpf-next/drivers/dpll/zl3073x/chan.c`
Purpose: cached state management for each hardware DPLL channel, including fetch/update from registers and commit back through the DPLL mailbox. Important symbols: `zl3073x_chan_state_fetch()`, `zl3073x_chan_state_update()`, `zl3073x_chan_state_set()`, mailbox operations via `zl3073x_mb_op()`, and config-change detection with `memcmp` on grouped fields. Integration/risk: depends on `core` register helpers and `regs.h`; partial state caching makes mailbox writes efficient, but stale cache or failed mid-sequence writes can desynchronize software and hardware expectations.
