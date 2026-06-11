# Research: sources/bpf-next/drivers/net/fddi/skfp/smttimer.c

Source group: `group-002680-96c9e09a49b1`
Grouped report: `Docs/researches/groups/group-002680-96c9e09a49b1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/smttimer.c`
- Purpose: Small delta-queue timer scheduler used by the SMT subsystem.
- Important symbols/config: `smt_timer_init`, `smt_timer_start`, `smt_timer_stop`, `smt_timer_done`, `smt_force_irq`, private `timer_done`.
- Dependencies: Uses external hardware timer hooks `hwt_init`, `hwt_start`, `hwt_stop`, `hwt_read` and emits `timer_event()` callbacks.
- Integration role: Provides relative-time scheduling for SMT/state-machine events independently of the Linux generic timer APIs.
- Risks:
  - Queue correctness depends on `tm_delta` bookkeeping and `timer_done()` being called before insertion for correction.
  - Time resolution is quantized to 16 microseconds via `time /= 16`, so caller units must match expectations.
- Study notes: The structure is a standard ordered delta list: first timer drives the hardware timer, expirations consume elapsed time, and completed timers dispatch tokens via `timer_event()`.
