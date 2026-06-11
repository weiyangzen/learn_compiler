# Research: sources/bpf-next/drivers/hv/mshv_irq.c

Source group: `group-001876-a250391d6f6f`
Grouped report: `Docs/researches/groups/group-001876-a250391d6f6f_research.md`

## `sources/bpf-next/drivers/hv/mshv_irq.c`
Purpose: guest IRQ routing-table management and translation from user-provided MSI routing entries to internal LAPIC interrupt descriptions.

Important symbols/configuration: `mshv_update_routing_table()` validates GSIs and `address_hi`, allocates a flexible `mshv_girq_routing_table`, enforces one MSI route per GSI, swaps it under `pt_irq_lock` using RCU, then calls `mshv_irqfd_routing_update()` and `synchronize_srcu_expedited()`. `mshv_ret_girq_entry()` safely fetches one routing entry under SRCU. `mshv_copy_girq_info()` decodes vector/APIC ID/interrupt type and arch-specific trigger or asserted bits.

Dependencies/integration: used by partition ioctl handling and irqfd injection paths. Depends on `mshv_root.h` routing structures and tracepoints.

Risks: only `address_hi == 0` MSI routes are accepted, so ABI is intentionally narrow. `mshv_ret_girq_entry()` returns an entry with `guest_irq_num` set but invalid otherwise when routing is absent, relying on callers to honor `girq_entry_valid`. Any mismatch between Hyper-V MSI encoding and the bit extraction in `mshv_copy_girq_info()` would misroute interrupts.

Study notes: this file is small but central to irqfd correctness; pair it with `mshv_eventfd.c` where cached routing snapshots are consumed.
