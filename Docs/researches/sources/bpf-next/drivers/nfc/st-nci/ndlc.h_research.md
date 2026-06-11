# Research: sources/bpf-next/drivers/nfc/st-nci/ndlc.h

Source group: `group-002926-d6b14aa2276f`
Grouped report: `Docs/researches/groups/group-002926-d6b14aa2276f_research.md`

## `sources/bpf-next/drivers/nfc/st-nci/ndlc.h`
Purpose: Public NDLC state definition and API for ST-NCI transport frontends and core.

Important symbols/configuration: `struct llt_ndlc` encapsulates timers, queues, `hard_fault`, `powered`, device pointer, and `nfc_phy_ops`.

Dependencies/integration: consumed by `core.c`, `i2c.c`, and `spi.c`; `st-nci.h` includes it to tie the overall driver together.

Risks/study notes: `hard_fault` is transport-global mutable state used as a sticky error latch across layers.
