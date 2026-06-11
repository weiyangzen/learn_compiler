# Research: sources/bpf-next/drivers/i2c/busses/i2c-pca-isa.c

Source group: `group-001913-655e0b181407`
Grouped report: `Docs/researches/groups/group-001913-655e0b181407_research.md`

## `sources/bpf-next/drivers/i2c/busses/i2c-pca-isa.c`
- Purpose: ISA-bus wrapper for PCA9564/PCA9665 using the generic PCA algorithm layer; exports one global adapter configured from module params instead of firmware discovery.
- Important symbols/config: module params `base`, `irq`, and `clock` drive `pca_isa_match()`/`probe()`; byte access is raw `inb/outb`; completion waits either on `wait_event_timeout()` plus IRQ or on polling with `udelay(100)`; `pca_isa_data` wires callbacks into `i2c-algo-pca`.
- Dependencies/integration/risks: depends on ISA core, port I/O, and `i2c_pca_add_bus()`; only one adapter instance is supported via global statics; reset support is effectively missing (`pca_isa_resetchip()` only warns), and resource handling is manual, so review error paths and shared-global assumptions when comparing to newer multi-instance drivers.
