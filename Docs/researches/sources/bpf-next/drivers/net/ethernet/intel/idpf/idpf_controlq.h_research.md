# Research: sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_controlq.h

Source group: `group-002509-562b0596b642`
Grouped report: `Docs/researches/groups/group-002509-562b0596b642_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/idpf/idpf_controlq.h`
- Purpose: internal control-queue definitions for descriptor layout, ring bookkeeping, hardware view, and helper macros.
- Important symbols: `struct idpf_ctlq_desc` defines the on-ring descriptor format, including direct/indirect parameter unions. Flag bits/macros (`IDPF_CTLQ_FLAG_*`) encode DD/ERR/BUF/RD/host-id semantics. `struct idpf_hw` stores mapped MMIO regions and the active control queues.
- Dependencies: includes `idpf_controlq_api.h` and Linux slab support. References `idpf_adapter`, `idpf_dma_mem`, and MMIO accessors implemented elsewhere.
- Integration role: bridges the abstract API layer with the concrete descriptor/ring and hardware memory model used by `idpf_controlq.c` and setup code.
- Risks: descriptor bitfield interpretation is low-level and easy to misuse. `IDPF_CTLQ_DESC_UNUSED` assumes the ring keeps one slot empty; callers must respect that invariant. `struct idpf_hw` mixes MMIO mapping metadata with queue pointers, so init ordering matters.
- Study notes: this is the place to understand the mailbox wire format and ring math before reading the implementation files.
