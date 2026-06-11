# Research: sources/bcc/libbpf-tools/slabratetop.h

Source group: `group-000070-bd46a8a7a2a5`
Grouped report: `Docs/researches/groups/group-000070-bd46a8a7a2a5_research.md`

## `sources/bcc/libbpf-tools/slabratetop.h`
Shared schema for slab-rate aggregation. `struct slabrate_info` holds a copied cache `name`, allocation `count`, and accumulated `size`; `CACHE_NAME_SIZE` bounds both kernel copies and user printing. This file defines the map value ABI only; keys stay private to the BPF side.
