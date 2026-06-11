# Research: sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.h

Source group: `group-002007-7349a1e9ef34`
Grouped report: `Docs/researches/groups/group-002007-7349a1e9ef34_research.md`

## `sources/bpf-next/drivers/infiniband/hw/usnic/usnic_vnic.h`
Purpose: type definitions and public interface for the usNIC vNIC resource manager. It defines the usNIC-to-vNIC resource taxonomy and the allocation/query API.

Important symbols: macro-generated `enum usnic_vnic_res_type`, `struct usnic_vnic_res`, `struct usnic_vnic_res_chunk`, `struct usnic_vnic_res_spec`, and the allocation/query functions declared below. `USNIC_VNIC_RES_TYPES` is the key configuration macro tying local resource kinds to underlying `vnic_res_type` values and human-readable descriptions.

Dependencies/integration: includes PCI and `vnic_dev.h`. Other driver code uses these declarations to reason about available queue, completion, and interrupt resources and to dump/debug them.

Risks/study notes: the enum ordering and macro expansion are effectively part of the internal ABI; `chunks[type]` indexing in the C file assumes they stay aligned. `USNIC_VNIC_RES_TYPE_EOL` acts as a sentinel and is used specially in loops.
