# Research: sources/bpf-next/drivers/infiniband/hw/mana/counters.c

Source group: `group-001995-b1547b8f163a`
Grouped report: `Docs/researches/groups/group-001995-b1547b8f163a_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mana/counters.c`
- Purpose: exposes hardware stats descriptors and GDMA-backed query paths for device-level and port/VF-level counters.
- Key symbols/deps: descriptor tables `mana_ib_port_stats_desc` / `mana_ib_device_stats_desc`, allocators `mana_ib_alloc_hw_*_stats`, fetchers `mana_ib_get_hw_*_stats`; depends on `mana_gd_send_request` and the command/response structs in `mana_ib.h`.
- Risks/study notes: `mana_ib_get_hw_stats()` ignores the `index` argument and dispatches solely on `port_num == 0`; counter ordering must stay locked to the enums in `counters.h` or userspace stats names/value indices drift.
