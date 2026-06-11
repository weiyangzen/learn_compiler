# Research: sources/bpf-next/block/Makefile

Source group: `group-000960-08d1b3e6b996`
Grouped report: `Docs/researches/groups/group-000960-08d1b3e6b996_research.md`

## `sources/bpf-next/block/Makefile`
Build manifest for the block subsystem. It defines the always-built core objects and conditionally adds feature-specific objects based on Kconfig symbols.

Important symbols/configuration:
- Core `obj-y` includes `bdev.o`, `bio.o`, `blk-core.o`, `blk-mq*.o`, `genhd.o`, `badblocks.o`, `partitions/`, `disk-events.o`, and more.
- Conditional objects match Kconfig: `blk-cgroup*.o`, `blk-throttle.o`, `blk-iolatency.o`, `blk-iocost.o`, `mq-deadline.o`, `kyber-iosched.o`, `bfq.o`, `bio-integrity*.o`, `blk-zoned.o`, `blk-wbt.o`, `blk-crypto*.o`, `holder.o`.
- BFQ is grouped via `bfq-y := bfq-iosched.o bfq-wf2q.o bfq-cgroup.o`.

Dependencies/integration:
- This file is the direct bridge from Kconfig symbols to compiled translation units.
- The presence of `badblocks.o`, `bdev.o`, and `bfq-cgroup.o` confirms they are core block-layer components rather than tests or tools.

Risks/study notes:
- Reading Makefile alongside Kconfig quickly shows which features are optional vs unconditional.
- Grouped targets like `bfq.o` hide multi-file composition; scheduler logic is spread across several sources.
