# Research: sources/binutils-gdb/sim/bfin/dv-bfin_sic.c

Source group: `group-000596-5a15d2cdf833`
Grouped report: `Docs/researches/groups/group-000596-5a15d2cdf833_research.md`

## `sources/binutils-gdb/sim/bfin/dv-bfin_sic.c`
Complex family-specific system interrupt controller with multiple register layouts, per-family I/O handlers, big static port maps, and forwarding logic from system interrupt inputs to CEC IVG outputs. The central mechanism is `bfin_sic_forward_interrupts()`, which applies `isr & imask`, decodes 4-bit IAR routing fields, and raises `ivg7..ivg15` ports; `bfin_sic_finish()` selects family behavior and seeds default IAR/IWR values by `type`. It is a key integration hub between peripherals and the core exception controller, but many behaviors are intentionally incomplete (software reset, wakeup logic, many writes), several defaults are marked `XXX`, and `bfin_sic_54x_port_event()` appears buggy because indices 1 and 2 also update `isr0` instead of `isr1`/`isr2`.
