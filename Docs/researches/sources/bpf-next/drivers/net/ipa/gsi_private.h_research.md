# Research: sources/bpf-next/drivers/net/ipa/gsi_private.h

Source group: `group-002684-a127a9f383eb`
Grouped report: `Docs/researches/groups/group-002684-a127a9f383eb_research.md`

## `sources/bpf-next/drivers/net/ipa/gsi_private.h`
- Purpose: Narrow internal header for `gsi.c` and `gsi_trans.c`, exposing only transaction/ring helpers not meant for the wider IPA driver.
- Important symbols/configuration: `GSI_RING_ELEMENT_SIZE` fixed at 16 bytes, plus prototypes for transaction-state transitions, transaction-map lookup, channel update/cancel helpers, doorbell/ring accessors, and TX accounting callbacks.
- Dependencies/integration: Sits between `gsi.c` and `gsi_trans.c`; allows the main runtime to manipulate transaction state without exposing these mechanics through `gsi.h`.
- Risks: The fixed ring element size is ABI-critical and assumed by both event and TRE layouts; any mismatch between this constant and hardware/register programming would break DMA/ring parsing system-wide.
- Study notes: This header effectively documents the division of labor: `gsi.c` owns hardware and interrupts, `gsi_trans.c` owns transaction bookkeeping.
