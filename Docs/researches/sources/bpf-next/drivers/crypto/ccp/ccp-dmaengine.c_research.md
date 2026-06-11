# Research: sources/bpf-next/drivers/crypto/ccp/ccp-dmaengine.c

Source group: `group-001229-cbda9783449b`
Grouped report: `Docs/researches/groups/group-001229-cbda9783449b_research.md`

## `sources/bpf-next/drivers/crypto/ccp/ccp-dmaengine.c`
Purpose: exposes CCP pass-through engine as a DMAengine memcpy/interrupt provider. Important symbols: module params `dma_chan_attr`/`dmaengine`, descriptor/cmd caches, `ccp_create_desc()`, `ccp_cmd_callback()`, `ccp_issue_pending()`, `ccp_dmaengine_register()/unregister()`. Dependencies: DMAengine core, CCP generic command API, pass-through no-DMA-map command flavor from `linux/ccp.h`, cache allocators. Integration role: splits memcpy SGs into CCP passthrough commands, tracks created/pending/active/complete DMA descriptors per channel, and maps completion into DMAengine cookies/callbacks. Risks/study notes: terminate/pause paths explicitly contain TODOs and may not synchronously stop active hardware work; cleanup relies on acked descriptors; DMA visibility can be forced public/private globally via module param.
