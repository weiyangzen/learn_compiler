# Research: sources/bpf-next/drivers/scsi/csiostor/csio_hw.h

Source group: `group-003192-aa7224b90955`
Grouped report: `Docs/researches/groups/group-003192-aa7224b90955_research.md`

## `sources/bpf-next/drivers/scsi/csiostor/csio_hw.h`
- Purpose: central hardware-facing header for the Chelsio FCoE driver. It defines adapter-wide limits, queue sizing, port/link state, management/event structures, interrupt modes, the top-level `struct csio_hw`, register access helpers, and public hardware APIs.
- Important symbols/config: `CSIO_MAX_PPORTS`, `CSIO_MAX_SCSI_QSETS`, `CSIO_MAX_MSIX_VECS`, queue size constants (`CSIO_FWEVT_*`, `CSIO_MGMT_*`), firmware floor `CSIO_MIN_T6_FW`, event enums `csio_evt` and `csio_hw_ev`, hardware flags `CSIO_HWF_*`, interrupt mode enum `csio_intr_mode`, and the per-port `struct link_config`.
- Core data model: `struct csio_hw` aggregates SCSI (`scsim`), WR/queue management (`wrm`), mailbox (`mbm`), management requests (`mgmtm`), lnode tree, port table `pport[]`, queue-set layout `sqset[][]`, chip ops, IRQ bookkeeping, pools, debugfs root, and cumulative stats.
- Dependencies: Linux PCI/workqueue/list/mempool APIs; SCSI FC transport; Chelsio headers `t4_hw.h`, `t4_regs.h`, `t4_msg.h`, `csio_wr.h`, `csio_mb.h`, `csio_scsi.h`, `csio_hw_chip.h`.
- Integration role: this is the shared contract consumed by init/ISR/mailbox/lnode/rnode code. Chip-specific backends hang off `chip_ops`; queue/interrupt logic uses the sizing/constants here; inline register accessors are the common MMIO path.
- Risks: many invariants are implicit rather than type-enforced, especially flag transitions, queue allocation phases (`Q_MEM_ALLOCED` vs `Q_FW_ALLOCED`), and assumptions that `vpd.cclk`, `pdev`, and `regstart` are valid. Large fixed arrays (`sqset[4][128]`, `msix_entries`) trade simplicity for memory footprint.
- Study notes: trace `csio_hw` lifecycle first, then follow `csio_config_queues()`, IRQ enable/disable, event queue processing, and lnode/rnode ownership from this struct outward.
