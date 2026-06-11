# Research: sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.h

Source group: `group-003945-d303015036fb`
Grouped report: `Docs/researches/groups/group-003945-d303015036fb_research.md`

## `sources/bpf-next/kernel/trace/rv/monitors/nomiss/nomiss.h`
Purpose/integration: generated automaton definition for `nomiss`; provides state/event/env enums and the transition matrix consumed by the HA monitor runtime.  
Symbols/config/deps: states are `ready`, `idle`, `running`, `sleeping`, `throttled`; events cover replenishment, server idle/stop, throttle, switch-in, suspend, and wakeup; envs are `clk`, `is_constr_dl`, `is_defer`. `env_max_stored_nomiss = is_constr_dl_nomiss` plus `HA_CLK_NS` indicates stored env slots and nanosecond timer use.  
Risks/study notes: `INVALID_STATE` entries are violation edges; only `ready` is final/acceptable, so long-lived runtime states rely on the monitor engine rather than final-state acceptance; any spec changes require regenerating this file, not editing it manually.
