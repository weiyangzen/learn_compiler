# Research: sources/binutils-gdb/sim/ppc/hw_opic.c

Source group: `group-000639-98fbb20f9c38`
Grouped report: `Docs/researches/groups/group-000639-98fbb20f9c38_research.md`

## `sources/binutils-gdb/sim/ppc/hw_opic.c`
- Purpose: psim device model for an OpenPIC/MPIC-style interrupt controller, covering external sources, per-CPU delivery, timers, IPIs, and register-level MMIO decoding.
- Important symbols: `hw_opic_device` is the full controller state; `opic_interrupt_source` and `opic_interrupt_destination` track pending/in-service routing; `opic_timer` ties timer registers to the event queue; `decode_opic_address` maps MMIO offsets to `opic_register` enums.
- Configuration/dependencies: depends heavily on `device_table.h` APIs for device-tree properties (`reg`, `interrupt-ranges`, `timer-frequency`, `vendor-identification`), attach-address translation, interrupt port decoding, and event scheduling. SMP width comes from `/openprom/options/smp`.
- Integration role: exports `hw_opic_device_descriptor`; receives external IRQs on `"irq"` input ports, raises `"intr"` and `"init"` output ports to processors, and services guest MMIO reads/writes for OpenPIC registers.
- Notable behavior: initialization tolerates leading invalid `reg` entries to handle PCI config-space quirks; timers are modeled via scheduled callbacks; ACK/EOI logic tracks current pending vs current in-service interrupt per destination.
- Risks/study notes: delivery fairness is explicitly biased toward CPU 0 (`find_lowest_dest` FIXME); timer code stores inhibited state in a mixed `base_count`/`count` scheme that is subtle; multicast/IPI/timer sources force certain polarity/trigger semantics; invalid register accesses hard-fail with `device_error`.
