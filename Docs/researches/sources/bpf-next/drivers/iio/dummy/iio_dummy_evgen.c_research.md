# Research: sources/bpf-next/drivers/iio/dummy/iio_dummy_evgen.c

Source group: `group-001944-d1a8052126d5`
Grouped report: `Docs/researches/groups/group-001944-d1a8052126d5_research.md`

## `sources/bpf-next/drivers/iio/dummy/iio_dummy_evgen.c`
Companion module that fabricates IRQs and sysfs “poke” endpoints for the dummy driver’s event path; it allocates a single global `iio_dummy_eventgen`, creates an IRQ simulator domain with 10 lines, exports helpers to allocate/free IRQs and retrieve fake register storage, and registers an `iio_bus_type` device exposing `poke_ev0..9`. Important symbols are `iio_dummy_evgen_get_irq()`, `iio_dummy_evgen_release_irq()`, `iio_dummy_evgen_get_regs()`, and `iio_evgen_poke()` which sets `IRQCHIP_STATE_PENDING`; risks are singleton/global design, no per-client isolation, and reliance on external sysfs writes to emulate hardware behavior.
