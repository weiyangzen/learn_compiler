# Research: sources/bpf-next/include/net/mana/hw_channel.h

Source group: `group-003836-88ddb9767cdb`
Grouped report: `Docs/researches/groups/group-003836-88ddb9767cdb_research.md`

## `sources/bpf-next/include/net/mana/hw_channel.h`
Purpose: defines the higher-level hardware communication channel layered on GDMA queues. Key symbols are bootstrap/init constants, HWC RX/TX OOB layouts, `hwc_work_request`, DMA buffer partitioning, CQ/WQ/channel context structs, and request send/create/destroy prototypes. Dependencies are `gdma.h` queue/WQE types plus completions, semaphores, and resource maps; integration role is synchronous/asynchronous control messaging during device bootstrap and runtime management. Risks/study notes: the in-flight request pool is indexed via `gdma_resource`; request/response max sizes are hard-limited to `0x1000`; RX/TX event handlers are callback-based, so lifetime of contexts and DMA buffers is critical.
