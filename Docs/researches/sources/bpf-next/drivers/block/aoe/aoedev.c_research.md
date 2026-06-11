# Research: sources/bpf-next/drivers/block/aoe/aoedev.c

Source group: `group-001059-fbe6b016ecc4`
Grouped report: `Docs/researches/groups/group-001059-fbe6b016ecc4_research.md`

## `sources/bpf-next/drivers/block/aoe/aoedev.c`
Purpose: AoE device registry, minor allocation, teardown/flush logic, and shared utility functions for device lifetime.

Important symbols/configuration: module param `aoe_dyndevs`; minor allocators `minor_get_*`; global `devlist`; reference drop `aoedev_put`; teardown paths `aoedev_downdev`, `aoedev_flush`, `freedev`, `freetgt`; lookup/allocate `aoedev_by_aoeaddr`.

Dependencies/integration: called from command, block, char, and net paths; teardown coordinates with workqueue flushes, blk-mq, timers, target/frame lists, and minor-number bookkeeping.

Risks: lifetime is flag-driven (`DEVFL_TKILL`, `FREEING`, `FREED`, etc.) and easy to get wrong; `flush` does three passes with lock dropping and restart labels; freeing waits on skb refcounts with sleep-based retry, implying leak risk if the network stack keeps refs too long.

Study notes: `aoedev_by_aoeaddr(..., do_alloc=1)` is the discovery-time creation point; devices start with a dummy timer until real RTT/retransmit logic is armed.
