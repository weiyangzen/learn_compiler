# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_dev.h

Source group: `group-002002-17985c1962ce`
Grouped report: `Docs/researches/groups/group-002002-17985c1962ce_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_dev.h`
- Purpose: central internal header defining device-wide state, subsystem tables, shared constants, logging helpers, and cross-module prototypes.
- Important symbols: driver identity/version macros, HCA flags (`MTHCA_FLAG_*`), opcode enums, `struct mthca_dev`, resource-table structs (`mthca_cmd`, `mthca_limits`, `mthca_*_table`), `MTHCA_GET`/`MTHCA_PUT` endianness helpers, and the full internal API surface.
- Dependencies: provider/doorbell headers plus broad kernel PCI/DMA/timer/synchronization facilities.
- Integration role: the internal backbone tying every source file together; almost every module includes this header.
- Risks: large shared struct encourages tight coupling; many subsystems store raw MMIO mappings and capability flags in one object, so init/teardown ordering matters.
- Study notes: `MTHCA_GET` and `MTHCA_PUT` are heavily relied on by mailbox decoders/builders and enforce size-based endianness conversion at compile time.
