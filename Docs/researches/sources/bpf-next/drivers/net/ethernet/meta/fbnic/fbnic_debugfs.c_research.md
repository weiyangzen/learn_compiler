# Research: sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_debugfs.c

Source group: `group-002585-b94cd0d86a58`
Grouped report: `Docs/researches/groups/group-002585-b94cd0d86a58_research.md`

## `sources/bpf-next/drivers/net/ethernet/meta/fbnic/fbnic_debugfs.c`
- Purpose: exports driver internals via `debugfs`, especially queue descriptors, TCAM state, firmware mailbox contents, firmware logs, and PCIe hardware stats.
- Important symbols/configuration: `fbnic_dbg_desc_open()` dispatches by ring doorbell offset to Tx work/completion, BDQ, or RCQ renderers; `fbnic_dbg_ring_show()` prints software and hardware ring pointers; `DEFINE_SHOW_ATTRIBUTE(...)` wraps most non-ring views; top-level per-device files are created in `fbnic_dbg_fbd_init()`.
- Dependencies: debugfs/seq_file APIs, `fbnic_ring` and queue helpers from `fbnic_txrx.h`, register/descriptor masks from `fbnic_csr.h`, firmware mailbox/log helpers from `fbnic_fw.*`, and TCAM/IP/MAC arrays from `fbnic.h`.
- Integration role: this is a diagnostic surface for live queue state and rule programming. The ring dump logic mirrors the descriptor formats in `fbnic_csr.h`, so it is a direct observability path for Tx/Rx issues.
- Risks: output is only as correct as the ring-type dispatch on `doorbell - csr_base`; a mismatched ring setup would decode with the wrong format. Most reads are lockless snapshots, so values can race with runtime updates. Firmware log dumping holds a spinlock while iterating and printing, which is safe in context here but worth noticing for long logs.
- Study notes: the descriptor printers are a compact guide to what the driver considers semantically important in each descriptor type. The mailbox debug view is especially useful for understanding `fbnic_fw.c`’s ring protocol.
