# Research: sources/bpf-next/drivers/ntb/hw/mscc/ntb_hw_switchtec.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/hw/mscc/ntb_hw_switchtec.c`
- **Purpose:** NTB hardware driver for Microsemi Switchtec PCIe switches. It implements `struct ntb_dev_ops` for memory windows, link state, doorbells, scratchpads, and crosslink mode, then registers via `class_interface` against `switchtec_class`.
- **Important symbols/config:** `struct switchtec_ntb` is the core state container tying `switchtec_dev` MMIO regions to NTB abstractions. Module params `max_mw_size` and `use_lut_mws` cap exposed MW size and enable LUT-backed windows. `shared_mw` is a DMA-coherent shared control block carrying `magic`, `link_sta`, `partition_id`, MW sizes, and scratchpads.
- **Dependencies:** Uses Linux NTB core (`linux/ntb.h`), PCI/MMIO helpers, IRQ APIs, workqueues, and Switchtec register layouts/types from `linux/switchtec.h`. Hardware behavior depends on NTB control/dbmsg register semantics, partition lock/configure/reset operations, and LUT/direct BAR programming.
- **Integration role:** Bridges Switchtec partitioned switch hardware into the generic NTB stack. `switchtec_ntb_add()` initializes partition pairing, requester-ID tables, optional crosslink setup, shared MW, db/message IRQs, and finally `ntb_register_device()`. Link coordination is partly software-defined through shared memory plus link messages (`MSG_LINK_*`).
- **Risks:** Heavy reliance on hardware state machines and exact MMIO ordering. `switchtec_ntb_mw_set_trans()` rejects misaligned addresses/sizes but still depends on peer-reported `mw_sizes`. Crosslink path rewires `mmio_peer_dbmsg` through a reserved LUT window, so setup failures can strand link/message routing. Cleanup of reserved LUT accounting is asymmetric and worth tracing carefully when studying reinit / remove paths.
- **Study notes:** Focus first on `switchtec_ntb_part_op()`, MW programming helpers (`*_mw_set_*`, `*_mw_clr_*`), `switchtec_ntb_init_crosslink()`, and link/message flow (`switchtec_ntb_link_status_update()`, `switchtec_ntb_message_isr()`). This file is both transport-facing and hardware-facing; the partition lock/configure sequence is the core invariant.
