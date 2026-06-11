# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_eq.c

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_eq.c`
- Purpose: event queue allocation, interrupt handling, event demultiplexing, EQ register mapping, and EQ ICM setup.
- Important symbols: EQ context/EQE layouts, event type enums and masks, `mthca_eq_int()`, Tavor vs Arbel interrupt handlers, `mthca_create_eq()`, `mthca_free_eq()`, `mthca_init_eq_table()`, `mthca_map_eq_icm()`.
- Dependencies: `mthca_cmd.h`, `mthca_config_reg.h`, CQ/QP/SRQ/CMD event callbacks, coherent DMA pages, request_irq/MSI-X APIs.
- Integration role: receives hardware async/completion/command notifications and routes them to CQ callbacks, QP/SRQ events, or firmware-command completions.
- Risks: owner-bit protocol and CI updates are synchronization-critical; EQ creation allocates DMA pages and a backing MR before SW2HW; interrupt setup differs substantially between Tavor, Arbel, shared INTx, and MSI-X.
- Study notes: `MTHCA_NUM_SPARE_EQE` is reserved so the driver can acknowledge progress before the HCA declares overflow; Arbel uses direct register writes for arm/set-CI while Tavor uses generic doorbells.
