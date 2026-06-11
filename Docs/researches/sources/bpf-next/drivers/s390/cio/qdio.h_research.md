# Research: sources/bpf-next/drivers/s390/cio/qdio.h

Source group: `group-003157-0c319a85ad7c`
Grouped report: `Docs/researches/groups/group-003157-0c319a85ad7c_research.md`

## `sources/bpf-next/drivers/s390/cio/qdio.h`
- Purpose: main internal header for QDIO queue state, helper macros, inline buffer-state instructions, and exported setup/runtime prototypes.
- Important symbols: `enum qdio_irq_states`, `struct qdio_q`, `struct qdio_irq`, SLSB state macros, `do_sqbs`, `do_eqbs`, and queue iteration macros.
- Dependencies: heavy dependency on QDIO ABI, CHSC, debug, page layout, and CSS general characteristics.
- Integration role: common contract across `qdio_main.c`, `qdio_setup.c`, `qdio_debug.c`, and `qdio_thinint.c`.
- Risks: many queue semantics are encoded in macros and inline helpers; queue ownership/state bits are easy to misuse. `struct qdio_irq` lifetime spans setup, activation, polling, thin interrupts, and debugfs.
- Study notes: treat this as the map for all QDIO code paths; it explains the meaning of buffer states and the IRQ/queue data model.
