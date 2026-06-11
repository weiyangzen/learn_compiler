# Research: sources/bpf-next/drivers/sbus/char/uctrl.c

Source group: `group-003165-8ccead43cb97`
Grouped report: `Docs/researches/groups/group-003165-8ccead43cb97_research.md`

## `sources/bpf-next/drivers/sbus/char/uctrl.c`
- Purpose: Tadpole TS102 microcontroller interface driver exposing a minimal miscdevice and internal transaction machinery for status queries.
- Important symbols: register layouts `struct uctrl_regs`/`ts102_regs`, bit definitions for FIFO/interrupt status, large `enum uctrl_opcode`, `struct uctrl_txn`, `struct uctrl_status`, transaction macros `WRITEUCTLDATA`/`READUCTLDATA`, and query helpers `uctrl_get_event_status()`/`uctrl_get_external_status()`.
- Dependencies: platform OF driver, MMIO via `sbus_readl/sbus_writel`, IRQ registration, miscdevice layer, and SPARC platform headers.
- Integration role: low-level control/status hook for the microcontroller; current user-facing API is almost empty aside from open triggering status refresh.
- Risks: `DEBUG` is hardcoded on, so verbose logging remains compiled in; `uctrl_ioctl()` implements no commands; `global_driver` makes the driver single-instance oriented; busy-wait FIFO polling macros have fixed retry counts and no explicit error return.
- Study notes: the open path just refreshes cached event/external status under `uctrl_mutex`; most of the opcode table is currently unused by exported file operations.
