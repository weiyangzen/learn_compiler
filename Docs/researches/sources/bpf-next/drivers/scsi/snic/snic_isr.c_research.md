# Research: sources/bpf-next/drivers/scsi/snic/snic_isr.c

Source group: `group-003279-e447ae7003c9`
Grouped report: `Docs/researches/groups/group-003279-e447ae7003c9_research.md`

## `sources/bpf-next/drivers/scsi/snic/snic_isr.c`
- Purpose: MSI-X interrupt handlers and interrupt setup/teardown for SNIC.
- Important symbols/deps: `snic_isr_msix_wq`, `snic_isr_msix_io_cmpl`, `snic_isr_msix_err_notify`, `snic_request_intr`, `snic_free_intr`, `snic_set_intr_mode`, `snic_clear_intr_mode`; depends on PCI MSI-X vectors, vNIC interrupt credit APIs, and higher-level WQ/FW CQ handlers.
- Risks/study notes: only MSI-X is supported in visible code; `snic_clear_intr_mode()` sets the vNIC mode to `INTX` after freeing vectors even though the driver does not operate in INTX mode, so treat that as state bookkeeping rather than a supported runtime mode.
