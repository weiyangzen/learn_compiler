# Research: sources/bpf-next/include/net/net_failover.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/net_failover.h`
Purpose: failover netdevice state and feature-mask definitions. Key symbols are `struct net_failover_info`, create/destroy prototypes, and VLAN/encapsulation feature masks. Dependencies include `<net/failover.h>` and netdevice stats types; integration role is tracking primary/standby devices and aggregated stats for failover interfaces. Risks/study notes: stats aggregation is protected by a spinlock, implying readers/writers outside this header must coordinate.
