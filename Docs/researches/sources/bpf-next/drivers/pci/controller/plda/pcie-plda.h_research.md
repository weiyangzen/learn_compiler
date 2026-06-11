# Research: sources/bpf-next/drivers/pci/controller/plda/pcie-plda.h

Source group: `group-002953-ff6269915880`
Grouped report: `Docs/researches/groups/group-002953-ff6269915880_research.md`

## `sources/bpf-next/drivers/pci/controller/plda/pcie-plda.h`
- Purpose: shared register definitions, event numbering, core structs, and small inline helpers for PLDA-based host drivers.
- Important symbols: `struct plda_pcie_rp` is the shared root-port object; `struct plda_msi`, `struct plda_event_ops`, `struct plda_pcie_host_ops`, and `struct plda_event` define the extension points used by `pcie-plda-host.c` and vendor drivers.
- Configuration/register model: exposes interrupt-register bit definitions (`IMASK_LOCAL`, `ISTATUS_LOCAL`, MSI/INTx/system-event bits), ATR registers for outbound/inbound translation, and convenience constants like `PLDA_MAX_NUM_MSI_IRQS` and `PLDA_MAX_EVENT_NUM`.
- Integration role: inline helpers such as `plda_pcie_enable_root_port()`, `plda_pcie_set_standard_class()`, `plda_pcie_disable_ltr()`, and `plda_pcie_write_rc_bar()` encapsulate common RC setup performed by StarFive and potentially other users.
- Risks: some masks are literal zero (`DMA_END_ENGINE_*`, doorbells), meaning event handling code must treat those sources specially or accept that they cannot be masked/decoded with simple bit tests.
- Study notes: the comment block mapping logical event numbers to interrupt bits is central for understanding the PLDA event-domain conversions.
