# Research: sources/bpf-next/include/linux/soc/ti/k3-ringacc.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/k3-ringacc.h`
- Purpose: public API for TI K3 Ring Accelerator queue/ring management.
- Important symbols: ring mode and element-size enums, `struct k3_ring_cfg`, request/free/reset/config/query/push/pop APIs, IRQ lookup, ring-pair allocation, TISCI init data, and DMA-rings init helper.
- Dependencies/integration: integrates with device-tree phandles, DMA-capable devices, optional proxy access, MSI/IRQ, and TI SCI resource management.
- Risks/study notes: ring mode changes semantics substantially: direct ring access vs message/credentials mode. Proxy use is supported only for non-exposed ring modes, so callers must align flags with mode.
