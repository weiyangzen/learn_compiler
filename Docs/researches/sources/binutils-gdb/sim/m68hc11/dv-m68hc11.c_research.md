# Research: sources/binutils-gdb/sim/m68hc11/dv-m68hc11.c

Source group: `group-000627-2b83c34b00da`
Grouped report: `Docs/researches/groups/group-000627-2b83c34b00da_research.md`

## `sources/binutils-gdb/sim/m68hc11/dv-m68hc11.c`
- Purpose: implements the core 68HC11/68HC12 CPU as a simulator hardware device, including register-space attachment, port I/O, reset/NMI/IRQ inputs, and synthetic input oscillators.
- Important symbols/config: `struct m68hc11cpu`, `struct input_osc`, `m68hc11cpu_ports`, option handlers `osc-set`/`osc-clear`/`osc-info`, `attach_m68hc11_regs`, `m68hc11cpu_set_port`, I/O hooks `m68hc11cpu_io_read_buffer` and `m68hc11cpu_io_write_buffer`.
- Dependencies: simulator hardware/event APIs (`sim_core_attach`, `hw_attach_address`, `hw_event_queue_schedule`), CPU wrapper type `struct m68hc11_sim_cpu`, and interrupt/timer helpers from `m68hc11-sim.h`.
- Integration role: this is the central device-tree node that other devices wire to for reset, capture, and port signal propagation; it also exposes simulator CLI controls for external oscillator inputs.
- Risks: `deliver_m68hc11cpu_interrupt` is empty even though IRQ/NMI/reset paths schedule it, so deferred interrupt delivery from port events looks unimplemented; `CPU_WRITE_PORT` is wired by `interp.c` but ignored here; `M6811_INIT` remap code uses `(val & 0x0F0) << 12` while info-printing uses low nibble for IO base, which looks inconsistent.
- Study notes: oscillator timing is expressed in CPU-frequency-derived quarter cycles; port A emulation also feeds pulse accumulator and input capture side effects.
