# Research: sources/binutils-gdb/sim/m68hc11/dv-m68hc11tim.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11tim.c`
- Purpose: simulates the timer subsystem: free-running counter, RTI, COP/overflow scheduling, output compare, and input capture.
- Important symbols/config: `struct m68hc11tim`, event types `COP_EVENT`, `RTI_EVENT`, `OVERFLOW_EVENT`, `COMPARE_EVENT`, counter state `clock_prescaler` and `tcnt_adjust`, helpers `cycle_to_string`, `m68hc11tim_timer_event`.
- Dependencies: simulator event queue, shared CPU cycle counters (`cpu_absolute_cycle`, `cpu_current_cycle`), timer-related IO register block, and interrupt manager.
- Integration role: attached to the CPU reset and capture ports; other devices signal captures through the `capture` port, while this device raises timer flags and pending interrupts.
- Risks: reset path only explicitly reinitializes a subset of timer registers by writing `TMSK2` and `PACTL`; compare/overflow scheduling depends on precise cycle bookkeeping and is sensitive to register-write ordering; the code mixes hardware semantics and simulator-cycle compensation in a way that is difficult to audit.
- Study notes: `TCNT` is not stored directly; reads derive it from `cpu_absolute_cycle - tcnt_adjust`, which is the key model to understand before tracing timer bugs.
