# Research: sources/bpf-next/drivers/mailbox/bcm-pdc-mailbox.c

Source group: `group-002071-8d879e930544`
Grouped report: `Docs/researches/groups/group-002071-8d879e930544_research.md`

## `sources/bpf-next/drivers/mailbox/bcm-pdc-mailbox.c`
- Purpose and key symbols: Broadcom PDC/MDE/FA2 mailbox driver for ring-based crypto/offload engines, using one ringset/channel per controller. Core state lives in `struct pdc_state`, with explicit TX/RX descriptor rings (`dma64dd`) and per-message fragment counts (`txin_numd`, `rxin_numd`).
- Dependencies and integration: integrates with `brcm_message` SPU messages, DMA pools, scatterlists, debugfs, and deferred RX processing via `system_bh_wq`. `pdc_send_data()` builds matching RX and TX descriptor lists for one request, and IRQ/workqueue processing reclaims descriptors and returns completions through `mbox_chan_received_data()`.
- Risks and study notes: ring fullness and fragment accounting are critical; the code assumes mailbox framework serialization around descriptor building. Error cleanup is not fully symmetric in `pdc_send_data()` when ring-space checks fail after DMA mapping, so mapping lifetime and ENOSPC behavior deserve close inspection.
