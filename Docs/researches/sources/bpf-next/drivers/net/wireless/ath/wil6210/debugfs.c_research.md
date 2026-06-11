# Research: sources/bpf-next/drivers/net/wireless/ath/wil6210/debugfs.c

Source group: `group-002769-12e6232bbbb0`
Grouped report: `Docs/researches/groups/group-002769-12e6232bbbb0_research.md`

## `sources/bpf-next/drivers/net/wireless/ath/wil6210/debugfs.c`
- Large debugfs control/inspection surface for the driver: DMA rings, status rings, mailbox, raw memory, WMI injection, PMC, recovery, temperature, link/radio stats, LEDs, suspend stats, and EDMA tuning.
- Key plumbing is `struct dbg_off`, `wil6210_debugfs_init_offset()`, and the `dbg_files`/`*_off` tables, which auto-build many files from field offsets or MMIO offsets. `wil6210_debugfs_init()` wires these into the wiphy debugfs dir and allocates per-node `wil_debugfs_iomem_data`.
- Strong dependencies on runtime PM (`wil_pm_runtime_get/put`), memory-access exclusion (`wil_mem_access_lock`), HALP vote/unvote, WMI commands, PMC helpers, TX/RX ring structures, status rings, and station/VIF state.
- Integration role is operational diagnostics plus live device mutation; many writes directly hit firmware or hardware registers (`wmi_send`, `wmi_led_cfg`, `wmi_link_stats_cfg`, raw MMIO x32 files).
- Risks: file-global selectors like `mem_addr`, `dbg_ring_index`, `dbg_txdesc_index`, `dbg_status_msg_index`, `dbg_sring_index` are explicitly “nasty hack” shared across devices; writable debugfs paths can alter live hardware state; some views dereference transient SKBs/rings and rely on careful locking rather than deep snapshots.
- Study notes: `DEFINE_SHOW_ATTRIBUTE(...)` generates most read-only seq-file fops; `compressed_rx_status` and several EDMA-related knobs must be set before interfaces are up.
