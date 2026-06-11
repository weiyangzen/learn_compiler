# Research: sources/bpf-next/drivers/s390/crypto/ap_card.c

Source group: `group-003158-2861339aa878`
Grouped report: `Docs/researches/groups/group-003158-2861339aa878_research.md`

## `sources/bpf-next/drivers/s390/crypto/ap_card.c`
- Purpose: AP card device implementation focused on sysfs attributes and card object construction.
- Important symbols: attribute handlers for hardware type, raw type, queue depth, functions, request counters, config/chkstop, and `max_msg_size`; `ap_card_create` allocates and initializes a card object.
- Dependencies: AP bus globals (`ap_queues`, `ap_queues_lock`), SCLP configure/deconfigure helpers, and `ap_bus.h` types.
- Integration role: card devices are the parent objects created during AP bus scans; sysfs state here reflects aggregate queue activity and card-level configuration.
- Risks: request counter aggregation locks `ap_queues_lock` while traversing all queues; `config_store` updates `ac->config` optimistically after SCLP call, so external state drift would have to be repaired by later rescans.
- Study notes: relatively thin wrapper; most operational logic still lives in AP bus / queue code.
