# Research: sources/bpf-next/arch/powerpc/platforms/powernv/opal-irqchip.c

Source group: `group-000847-40d65bb474c9`
Grouped report: `Docs/researches/groups/group-000847-40d65bb474c9_research.md`

## `sources/bpf-next/arch/powerpc/platforms/powernv/opal-irqchip.c`
- Purpose: implements an irqchip/irqdomain for OPAL firmware events so OPAL event bits can be handled as Linux IRQs.
- Important symbols/config: `opal_handle_events()`, `opal_interrupt()`, `opal_event_mask()/unmask()`, `opal_event_request()`, `opal_event_init()`, `MAX_NUM_EVENTS`, `last_outstanding_events`, `opal_event_irqchip.mask`.
- Dependencies: OPAL event polling/interrupt APIs, IRQ domain core, DT parsing of `/ibm,opal` `interrupts` or legacy `opal-interrupts`, `generic_handle_domain_irq()`.
- Integration role: creates a linear irqdomain for `"ibm,opal-event"`, maps OPAL event numbers to Linux IRQs, requests backing host IRQs from `/ibm,opal`, and wakes the OPAL poller when masked events become pending.
- Risks: event handling is split between interrupt context and poller context using `last_outstanding_events`; masking only updates a software bitmask, so ordering bugs could strand pending events until `opal_wake_poller()` runs.
- Study notes: supports both new-style standard DT IRQ descriptions and older `opal-interrupts`; handlers are level-only (`IRQ_TYPE_LEVEL_HIGH`) because OPAL keeps asserting until firmware state is cleared.
