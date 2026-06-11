# Research: sources/bpf-next/include/rdma/ib_smi.h

Source group: `group-003842-83cfb21e1d25`
Grouped report: `Docs/researches/groups/group-003842-83cfb21e1d25_research.md`

## `sources/bpf-next/include/rdma/ib_smi.h`
Purpose: subnet-management interface definitions for SMP packets and core SM attribute payloads. Important symbols: `struct ib_smp`, SMP attribute IDs, `struct ib_port_info`, `struct ib_node_info`, `struct ib_vl_weight_elem`, trap numbers/flags, `ib_get_smp_direction()`, and `ib_init_query_mad()`. Dependencies/integration: layered on `ib_mad.h`; supplies the wire-format objects used by subnet management operations and notices. Risks are packed fixed-layout structures carrying mixed-width fields with comments for bit slicing rather than helpers, making misencoding easy; study note: `ib_init_query_mad()` shows the canonical initialization for a routed subnet-management GET.
