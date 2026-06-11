# Research: sources/bpf-next/include/net/netdev_queues.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/netdev_queues.h`
Purpose: queue configuration/statistics and lockless TX stop/wake helper API for netdevices. Important symbols include queue config/stat structs, `netdev_stat_ops`, `netdev_queue_mgmt_ops`, queue-config/getters, queue leasing capability checks, and the `netif_txq_*` / `netif_subqueue_*` macros implementing producer-consumer barrier rules. Dependencies are netdevice, netlink extack, DMA device access, and BQL; integration role is both control-plane (queue management/stats) and datapath (safe stop/wake patterns). Risks/study notes: the stop/wake macros assume single-producer/single-consumer concurrency and up-to-date descriptor availability expressions; misuse outside documented contexts can leave queues improperly scheduled.
