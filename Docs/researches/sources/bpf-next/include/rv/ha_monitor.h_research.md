# Research: sources/bpf-next/include/rv/ha_monitor.h

Source group: `group-003844-b870df8b1ad6`
Grouped report: `Docs/researches/groups/group-003844-b870df8b1ad6_research.md`

## `sources/bpf-next/include/rv/ha_monitor.h`
- Purpose: extends the deterministic monitor runtime to hybrid automata by adding environment variables, constraint checks, and optional timers.
- Important symbols: hook overrides map DA callbacks to HA handlers; environment helpers like `ha_get_clk_ns/jiffy`, `ha_reset_clk_*`, `ha_set_invariant_*`, `ha_invariant_passed_*`, and `ha_inv_to_guard()` manage clock-like env values; timer backends are selected by `HA_TIMER_TYPE`.
- Dependencies/integration: includes `rv/da_monitor.h` after redefining hooks, then adds timer, seq_buf, and optional reactor behavior. Requires monitor-specific implementations of `ha_get_env()` and `ha_verify_constraint()`.
- Risks: env storage has dual semantics (guard timestamp vs invariant expiration), and the comments explicitly warn about representation switching; timer behavior differs across wheel/hrtimer/none modes and across monitor topologies.
- Study notes: understand the env-store contract before reading generated HA models. `__ha_monitor_timer_callback()` is the timeout failure path equivalent to an invalid transition with `EVENT_NONE`.
