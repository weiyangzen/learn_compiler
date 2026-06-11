# Research: sources/bpf-next/drivers/soc/fsl/qe/qe_ports_ic.c

Source group: `group-003287-407598e20dca`
Grouped report: `Docs/researches/groups/group-003287-407598e20dca_research.md`

## `sources/bpf-next/drivers/soc/fsl/qe/qe_ports_ic.c`
- Small interrupt-controller driver for QE I/O port interrupts, added as a separate chained IRQ domain with 32 lines.
- Important symbols are register offsets `CEPIER`/`CEPIMR`/`CEPICR`, `struct qepic_data`, irq chip ops (`qepic_mask`, `qepic_unmask`, `qepic_end`, `qepic_set_type`), the cascade handler, and `qepic_probe()`.
- Depends on the generic IRQ/irqdomain/platform framework and MMIO bit helpers. Integration role is narrower than `qe_ic.c`: it handles QE port interrupt events specifically.
- Risks/study notes: supports only falling-edge vs “both/none” sense configuration in the visible code. `qepic_cascade()` unconditionally passes the result of `qepic_get_irq()` to `generic_handle_irq()`, so a `-1` return path would be worth auditing in surrounding kernel IRQ semantics.
