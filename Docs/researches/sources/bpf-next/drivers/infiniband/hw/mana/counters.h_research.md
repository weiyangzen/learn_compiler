# Research: sources/bpf-next/drivers/infiniband/hw/mana/counters.h

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/counters.h`
- Purpose: declares the counter enums and the RDMA stats entry points.
- Key symbols/deps: `enum mana_ib_port_counters`, `enum mana_ib_device_counters`, and prototypes for allocation/fetch functions.
- Risks/study notes: enum order is ABI-relevant to `stats->value[]` population in `counters.c`; changing it would silently remap statistics names.
