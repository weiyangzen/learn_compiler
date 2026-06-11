# Research: sources/binutils-gdb/sim/mn10300/dv-mn103tim.c

Source group: `group-000629-fb4d28630d47`
Grouped report: `Docs/researches/groups/group-000629-fb4d28630d47_research.md`

## `sources/binutils-gdb/sim/mn10300/dv-mn103tim.c`
MN103002 timer device model for 8-bit timers 0-3, 16-bit timers 4-5, and special-case timer 6, including memory-mapped mode/base/counter registers and interrupt outputs.

Important symbols/configuration:
- `struct mn103tim` stores mapped blocks, regular timer regs, runtime timer state, and special timer-6 regs
- `mn103tim_finish` initializes timer registers and event slots
- `write_mode_reg` starts/stops timers 0-5, computes cascade dividers, and schedules `do_counter_event`
- `write_tm6md` handles timer 6 start/stop and schedules `do_counter6_event`
- `read_counter` derives current count from `start`, `div_ratio`, and queue time instead of storing a live counter

Dependencies/integration:
- Uses event queue scheduling and emits underflow/compare interrupt outputs via named ports
- Expected to feed `mn103int` interrupt input lines

Risks:
- Timer 6 is only partially special-cased; compare A/B registers exist but visible event generation only covers underflow
- Cascading rules are enforced with aborts, and several hardware invariants are assumed rather than modeled leniently
- Counter state is computed, not fully materialized, so writes during active counting rely on those assumptions

Study notes:
- The distinction between `reg[*].base/mode` and `timer[*].start/div_ratio/event` is central
- Read `write_mode_reg` and `read_counter` together to understand how timer state is represented
