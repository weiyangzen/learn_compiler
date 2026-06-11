# Research: sources/bpf-next/drivers/scsi/fnic/fnic_isr.c

Source group: `group-003203-8801868c67e1`
Grouped report: `Docs/researches/groups/group-003203-8801868c67e1_research.md`

## `sources/bpf-next/drivers/scsi/fnic/fnic_isr.c`
Purpose: interrupt-mode abstraction for FNIC. It wires INTx/MSI/MSI-X vectors to queue completion, link notification, and error handling.

- Important symbols: `fnic_isr_legacy()`, `fnic_isr_msi()`, and MSI-X split handlers (`fnic_isr_msix_rq`, `fnic_isr_msix_wq`, `fnic_isr_msix_wq_copy`, `fnic_isr_msix_err_notify`); `fnic_request_intr()` populates per-vector names/handlers; `fnic_set_intr_mode_msix()` and `fnic_set_intr_mode()` choose and normalize queue/vector counts.
- Dependencies: PCI IRQ vector APIs, vNIC interrupt credit APIs, and FNIC completion handlers (`fnic_wq_copy_cmpl_handler`, `fnic_wq_cmpl_handler`, `fnic_rq_cmpl_handler`, `fnic_handle_link_event`, `fnic_log_q_error`).
- Integration role: enforces the coupling between chosen interrupt mode and queue topology. `fnic_set_intr_mode_msix()` rewrites `rq_count`, `raw_wq_count`, `wq_copy_count`, `wq_count`, `cq_count`, and `err_intr_offset`, which downstream resource allocation relies on.
- Risks: MSI-X copy-WQ IRQ indexing is derived from `irq - fnic->msix[0].irq_num` with fallback search, so mismatches are handled but are fragile; handler work limits are `-1` in many paths, so interrupt service may drain entire queues.
- Study notes: read this together with `fnic_res.c` and `fnic_main.c`; the driver first discovers firmware resource counts, then shrinks/remaps them to fit the selected IRQ mode.
