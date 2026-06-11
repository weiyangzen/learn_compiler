# Research: sources/bpf-next/drivers/pcmcia/electra_cf.c

Source group: `group-002965-147d2fb7bf8e`
Grouped report: `Docs/researches/groups/group-002965-147d2fb7bf8e_research.md`

## `sources/bpf-next/drivers/pcmcia/electra_cf.c`
Purpose: PA Semi Electra CompactFlash socket driver with GPIO-driven presence/power control and static mappings. Important symbols: `struct electra_cf_socket`, poll/IRQ combo via `electra_cf_timer()` and `electra_cf_irq()`, `electra_cf_get_status()` always reporting CF as 3.3V, `electra_cf_set_socket()` mapping reset to power-off and using GPIO set/clear registers, and DT-based probe reading memory, I/O, IRQ, and GPIO properties. Dependencies: OF resource/IRQ APIs, PowerPC-style little-endian MMIO helpers, `pccard_static_ops`, PCMCIA socket core. Integration role: exposes a CF slot as a PCMCIA socket on DT-described Electra hardware, relying on periodic polling plus IRQ nudges for detect changes. Risks/study notes: voltage handling is narrow and CF-specific; GPIO property reads use raw `of_get_property()` integer cells rather than modern GPIO descriptors; `active` timer loop is the real steady-state detection mechanism.
