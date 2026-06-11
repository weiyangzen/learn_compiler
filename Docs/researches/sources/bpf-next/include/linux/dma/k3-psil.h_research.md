# Research: sources/bpf-next/include/linux/dma/k3-psil.h

Source group: `group-003753-b1a094427bf9`
Grouped report: `Docs/researches/groups/group-003753-b1a094427bf9_research.md`

## `sources/bpf-next/include/linux/dma/k3-psil.h`
Purpose: PSI-L endpoint configuration API for TI K3 UDMA/PKTDMA style hardware.

Important symbols: `K3_PSIL_DST_THREAD_ID_OFFSET`, `enum udma_tp_level`, `enum psil_endpoint_type`, `struct psil_endpoint_config`, and `psil_set_new_ep_config()`. Dependencies include basic types and `struct device`.

Integration role: drivers can describe endpoint mode, throughput class, packet/TR mode, PDMA quirks, PS-data usage, and mapped-channel/flow layout, then register an updated config by name. Risks: many fields are hardware-semantics-heavy bitfields and IDs, so mismatches will be subtle; mapped-channel flow fields must be self-consistent.

Study notes: the comments are effectively the schema for PSIL endpoint descriptors.
