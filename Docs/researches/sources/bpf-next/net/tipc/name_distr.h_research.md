# Research: sources/bpf-next/net/tipc/name_distr.h

Source group: `group-004150-267311224e23`
Grouped report: `Docs/researches/groups/group-004150-267311224e23_research.md`

## `sources/bpf-next/net/tipc/name_distr.h`
- Purpose: public definition of the distributed publication record and exported name-distribution APIs.
- Important symbols/config: `ITEM_SIZE` is `sizeof(struct distr_item)`; `struct distr_item` contains `type/lower/upper/port/key`, all explicitly in network byte order.
- Dependencies/integration: includes `name_table.h`; the struct is the on-wire payload consumed by `name_distr.c` sender/receiver logic and by peers parsing `NAME_DISTRIBUTOR` messages.
- Risks: there is no node field in `distr_item`; receiver correctness depends on message header origin metadata. Byte-order conversion is mandatory at both ends.
- Study notes: this file is small but ABI-relevant because `ITEM_SIZE` drives batching and message sizing in `named_distribute()`.
