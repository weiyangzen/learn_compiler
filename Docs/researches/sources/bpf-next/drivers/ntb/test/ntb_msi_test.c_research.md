# Research: sources/bpf-next/drivers/ntb/test/ntb_msi_test.c

Source group: `group-002929-cea29a979795`
Grouped report: `Docs/researches/groups/group-002929-cea29a979795_research.md`

## `sources/bpf-next/drivers/ntb/test/ntb_msi_test.c`
- **Purpose:** Debug/test client demonstrating how to exchange NTB MSI descriptors between peers and trigger peer MSI interrupts through debugfs.
- **Important symbols/config:** `num_irqs` module param controls how many local IRQs/descriptors to allocate. `struct ntb_msit_ctx` contains per-peer descriptor arrays plus per-local-IRQ occurrence counters. `setup_work` performs MW setup and descriptor publication after link-up.
- **Dependencies:** Uses NTB core, NTB MSI helper APIs (`ntb_msi_init`, `ntb_msi_setup_mws`, `ntbm_msi_request_irq`, `ntb_msi_peer_trigger`), scratchpads for descriptor exchange, doorbells for peer notification, and debugfs for control/inspection.
- **Integration role:** Minimal reference client for MSI-over-NTB. Local descriptors are written into local spads; peer reads them after a doorbell and stores them in `nm->peers[peer].msi_desc`. Debugfs `trigger` then MMIO-fires the chosen peer descriptor.
- **Risks:** The `devm_kzalloc(&ntb->dev, struct_size(nm, peers, peers), ...)` allocation is suspicious: `struct_size()` expects a flexible-array member name, and the visible struct uses `peers[]`; the second `peers` argument as a count is plausible, but worth checking against actual macro usage. Peer descriptor publication is asynchronous and uses scratchpads as plain shared state, so stale/incomplete reads are possible if link state churns.
- **Study notes:** Focus on `ntb_msit_setup_work()`, `ntb_msit_db_event()`, and the debugfs interface creators. This file is a compact example of how the generic MSI helper is intended to be consumed.
