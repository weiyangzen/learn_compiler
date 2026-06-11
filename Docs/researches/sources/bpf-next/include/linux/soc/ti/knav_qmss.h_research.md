# Research: sources/bpf-next/include/linux/soc/ti/knav_qmss.h

Source group: `group-003813-b8b924539ea2`
Grouped report: `Docs/researches/groups/group-003813-b8b924539ea2_research.md`

## `sources/bpf-next/include/linux/soc/ti/knav_qmss.h`
- Purpose: API for TI Keystone Navigator QMSS queues and descriptor pools.
- Important symbols: queue type/flag constants, queue control enum, notifier config, queue open/close/control/push/pop APIs, pool create/destroy/descriptor map/unmap helpers, and readiness query.
- Dependencies/integration: queue operations are DMA-address oriented, while pools manage descriptor memory and address translation for those queues.
- Risks/study notes: queue handles are opaque `void *`, so type misuse is easy. Queue IDs include negative sentinel values cast to unsigned, which is deliberate but non-obvious.
