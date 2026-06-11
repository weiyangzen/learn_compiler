# Research: sources/bpf-next/include/rdma/opa_smi.h

Source group: `group-003843-6f20bc42aec9`
Grouped report: `Docs/researches/groups/group-003843-6f20bc42aec9_research.md`

## `sources/bpf-next/include/rdma/opa_smi.h`
- Purpose: OPA subnet-management packet and attribute definitions.
- Important symbols: `struct opa_smp`, OPA SMP data sizes/constants, attribute IDs (`OPA_ATTRIB_ID_*`), `struct opa_node_description`, `struct opa_node_info`, and helpers `opa_get_smp_direction`, `opa_get_smp_data`, `opa_get_smp_data_size`, `opa_get_smp_header_size`.
- Dependencies: `rdma/ib_mad.h` and `rdma/ib_smi.h`; reuses generic SMP direction logic by casting to `struct ib_smp`.
- Integration role: adapts generic subnet-management handling to OPA’s larger/alternate SMP formats, especially directed-route vs LID-routed payload sizing.
- Risks: `struct opa_smp` is packed and transport-class-sensitive; callers must select the correct route union member based on `mgmt_class`.
- Study notes: the DR-vs-LID distinction is the main behavioral fork here. The helper trio at the end is the safe way to abstract that difference.
