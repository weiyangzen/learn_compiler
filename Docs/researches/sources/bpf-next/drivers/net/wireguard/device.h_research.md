# Research: sources/bpf-next/drivers/net/wireguard/device.h

Source group: `group-002719-dca3eda97bbb`
Grouped report: `Docs/researches/groups/group-002719-dca3eda97bbb_research.md`

## `sources/bpf-next/drivers/net/wireguard/device.h`
Purpose: core `wg_device` state definition plus queue helper structs (`multicore_worker`, `crypt_queue`, `prev_queue`). Important fields: socket pointers, `creating_net`, static identity, workqueues, peer/index hash tables, allowed IP trie, update/socket mutexes, peer/device lists, fwmark, listen port.
Dependencies/integration: shared by nearly every WireGuard source file; encodes the object graph that ties sockets, crypto queues, peers, and netdevice state together. Risks/study notes: structure layout matters for concurrency and teardown; `prev_queue.empty` intentionally aliases first members of `struct sk_buff`, so queue semantics depend on that ABI assumption.
