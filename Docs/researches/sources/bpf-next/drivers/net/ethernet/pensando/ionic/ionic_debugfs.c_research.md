# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.c

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_debugfs.c`
Purpose: debugfs instrumentation for device identity, queue/CQ internals, interrupt registers, notify status, and RX filter tables.

Important symbols/configuration: `ionic_debugfs_create()/destroy()` own the top-level `ionic/` directory; `ionic_debugfs_add_dev()/add_ident()/add_sizes()/add_lif()/add_qcq()` populate per-device and per-LIF trees; `lif_filters_show()` dumps installed RX filters by type and state.

Dependencies: `CONFIG_DEBUG_FS`, debugfs/seq_file helpers, and internal queue/LIF/filter structs from other ionic headers.

Integration role: optional operator/developer observability for live queue descriptors, MMIO interrupt registers, and filter state, used during bring-up and debug but not required for function.

Risks: descriptor blobs expose raw live DMA rings via debugfs, which is powerful for debugging but sensitive. Some allocations use `devm_kzalloc()` for blob wrappers tied to device lifetime, while debugfs entries can be removed earlier; that is fine but worth noting. No explicit locking protects most live numeric fields displayed.

Study notes: `intr_ctrl_regset->base = &idev->intr_ctrl[intr->index]` shows interrupt control registers are laid out per-vector in BAR0. Notifyblock files reflect DMA-updated status memory rather than active admin commands.
