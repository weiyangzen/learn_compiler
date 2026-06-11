# Research: sources/bpf-next/drivers/infiniband/hw/efa/efa_common_defs.h

Source group: `group-001978-0f6dd19c8e30`
Grouped report: `Docs/researches/groups/group-001978-0f6dd19c8e30_research.md`

## `sources/bpf-next/drivers/infiniband/hw/efa/efa_common_defs.h`
This is a tiny common ABI helper header for EFA. Its important symbols are the spec version constants, `EFA_GET`/`EFA_SET` wrappers over Linux `FIELD_GET`/`FIELD_PREP`, and `struct efa_common_mem_addr` for split 64-bit DMA addresses. The integration role is broad because these helpers are used anywhere the driver encodes or decodes firmware bitfields; risk is mostly mechanical: every mask name must follow the `FOO_MASK` convention and there is no runtime range checking when packing values.
