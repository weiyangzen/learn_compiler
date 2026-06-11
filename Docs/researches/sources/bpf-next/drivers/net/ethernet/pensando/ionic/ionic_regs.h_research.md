# Research: sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_regs.h

Source group: `group-002611-8c6b32fd7e3e`
Grouped report: `Docs/researches/groups/group-002611-8c6b32fd7e3e_research.md`

## `sources/bpf-next/drivers/net/ethernet/pensando/ionic/ionic_regs.h`
- Purpose: minimal MMIO register helper header for interrupt-control and doorbell programming.
- Important symbols/configuration: `struct ionic_intr` models one interrupt control block; `IONIC_INTR_CTRL_COAL_MAX` and `enum ionic_intr_credits_bits` define credit/coalescing semantics; inline helpers `ionic_intr_coal_init`, `ionic_intr_mask`, `ionic_intr_credits`, `ionic_intr_clean`, `ionic_intr_mask_assert` perform MMIO writes; `enum ionic_dbell_bits` and `ionic_dbell_ring` define queue doorbell encoding.
- Dependencies/integration role: used directly by queue enable/disable/NAPI completion paths in `ionic_lif.c` and by other low-level driver code. This header is the software view of the NIC’s interrupt and doorbell register ABI.
- Risks: these helpers are tiny but hardware-critical. Incorrect credit counts, ring selectors, or QID/index bit packing can stall queues or wedge interrupts. `ionic_intr_credits` clamps overlarge credit values using a `WARN_ON_ONCE`, so caller bugs degrade into partial runtime recovery rather than hard failure.
- Study notes: pair this file with the queue control flows in `ionic_lif.c`. It explains how queue producer indices, interrupt unmask/rearm, and coalescing writes are actually issued to the device.
