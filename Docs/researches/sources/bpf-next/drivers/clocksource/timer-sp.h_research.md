# Research: sources/bpf-next/drivers/clocksource/timer-sp.h

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-sp.h`
Header defining the register map abstraction for SP804-family timers and some platform variants. Important items are the generic register offsets/bits, `struct sp804_timer` describing layout differences, and `struct sp804_clkevt` capturing mapped register pointers plus width/reload state. Integration role: used by Integrator and SP804 drivers to share register semantics while handling 16/32/64-bit variants. Study notes: this is pure layout/configuration metadata; behavior lives in `timer-integrator-ap.c` and `timer-sp804.c`.
