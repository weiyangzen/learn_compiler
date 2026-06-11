# Research: sources/bpf-next/drivers/md/raid5.h

Source group: `group-002099-52ceee007d3e`
Grouped report: `Docs/researches/groups/group-002099-52ceee007d3e_research.md`

## `sources/bpf-next/drivers/md/raid5.h`
- Purpose: primary internal header for MD RAID5/6 stripe-cache logic; documents stripe/buffer state machines, async parity/check/reconstruct flows, cache geometry, reshape handling, journaling/cache hooks, and worker-group layout.
- Important symbols: `struct stripe_head`, `struct r5dev`, `struct stripe_head_state`, `struct r5conf`, `enum check_states`, `enum reconstruct_states`, `enum r5dev_flags`, stripe state bits like `STRIPE_HANDLE`/`STRIPE_LOG_TRAPPED`, op bits like `STRIPE_OP_RECONSTRUCT`, algorithm constants and validators, plus helpers such as `r5_next_bio()` and `RAID5_STRIPE_*`.
- Dependencies/integration: pulls in XOR, DMA engine, local locks, MD types, async-tx-oriented op scheduling, page-size-dependent stripe layouts, journal types (`r5l_io_unit`, `ppl_io_unit`), and worker pools used by raid5 core implementation files.
- Risks/study notes: correctness depends on tightly specified flag/refcount transitions, partial lockless visibility outside `STRIPE_ACTIVE`, page-size conditional layout branches, and many concurrent subsystems (reshape, preread plugging, journal/cache, replacement disks, batching). This file is the map for understanding later `.c` files.
