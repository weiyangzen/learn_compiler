# Research: sources/binutils-gdb/sim/mips/dv-tx3904tmr.c

Source group: `group-000628-a6e1cfe9ea0d`
Grouped report: `Docs/researches/groups/group-000628-a6e1cfe9ea0d_research.md`

## `sources/binutils-gdb/sim/mips/dv-tx3904tmr.c`
- Purpose: TX3904 timer/counter device model with interval, pulse-generator, and watchdog modes, MMIO control registers, interrupt/flip-flop outputs, and event-driven ticking.
- Important symbols/configuration: `struct tx3904tmr` stores control/status registers, compare values, current counter `trr`, clock divisors, flip-flop state, and scheduled event; `deliver_tx3904tmr_tick` advances time and enforces per-mode behavior.
- Dependencies/integration: uses simulator hardware/property/event APIs, MMIO attach via `reg`, optional `clock` and `ext` properties, and emits `int` and `ff` port events.
- Risks/study notes: the device reschedules itself at `divisor*3/4`, intentionally oversampling relative to counter increments; timing correctness depends on `sim_events_time` and accumulated `roundoff_ticks`; comments note missing edge-sensitivity and imperfect mode fidelity, so this is functional rather than cycle-accurate.
