# Research: sources/bpf-next/drivers/s390/crypto/zcrypt_queue.c

Source group: `group-003160-caa76fab36fc`
Grouped report: `Docs/researches/groups/group-003160-caa76fab36fc_research.md`

## `sources/bpf-next/drivers/s390/crypto/zcrypt_queue.c`
Purpose: common queue object lifecycle and sysfs management for zcrypt AP queues. Important symbols: `online`/`load` sysfs attributes, `zcrypt_queue_force_online`, `zcrypt_queue_alloc/free/get/put`, `zcrypt_queue_register`, and `zcrypt_queue_unregister`. Dependencies/integration: links queues into parent `zcrypt_card` lists, creates common sysfs state, and conditionally registers RNG devices when the queue ops expose `.rng`. Risks/study notes: writing `online=0` immediately flushes queued work, registration error handling must unwind both sysfs and card references correctly, and queue liveness combines AP hardware state with driver-maintained `zq->online`.
