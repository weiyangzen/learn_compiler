# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.h

Source group: `group-002610-726a2bb4d93c`
Grouped report: `Docs/researches/groups/group-002610-726a2bb4d93c_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_dev.h`
Purpose: private device/queue ABI header defining queue, CQ, buffer, and device-side state plus many limits and static layout assertions.

Important symbols/configuration: descriptor/ring limits (`IONIC_MAX_TX_DESC`, `IONIC_DEF_TXRX_DESC`, deadlines, expdb stride constants), `struct ionic_dev_bar`, `struct ionic_dev`, `struct ionic_queue`, `struct ionic_cq`, TX/RX/admin descriptor info structs, and inline helpers `ionic_intr_init()`, `ionic_q_space_avail()`, `ionic_q_has_space()`.

Dependencies: Linux atomic/mutex/workqueue/skbuff/BPF types plus protocol/layout types from `ionic_if.h`, `ionic_regs.h`, and `ionic_api.h`.

Integration role: core private header shared across essentially all ionic modules. It captures software representations of MMIO state, DMA rings, queue/CQ metadata, CMB addresses, and exported low-level APIs.

Risks: many fields are performance-sensitive and `____cacheline_aligned_in_smp`; careless edits could affect datapath layout. Queue unions overlay several descriptor-pointer types, so type misuse is easy. The compile-time `static_assert`s are critical ABI guards; breaking them would invalidate firmware/hardware expectations.

Study notes: `IONIC_XDP_MAX_LINEAR_MTU` and XDP-related fields show the driver is designed for XDP integration even though the actual XDP logic is outside this prompt. `cmb_*` fields mirror the discovery logic in `ionic_dev.c`.
