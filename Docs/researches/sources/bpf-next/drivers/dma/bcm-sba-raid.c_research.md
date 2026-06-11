# Research: sources/bpf-next/drivers/dma/bcm-sba-raid.c

Source group: `group-001260-c0a3cf1e91d6`
Grouped report: `Docs/researches/groups/group-001260-c0a3cf1e91d6_research.md`

## `sources/bpf-next/drivers/dma/bcm-sba-raid.c`
- Purpose: DMAengine wrapper for Broadcom SBA RAID offload accessed through a mailbox-backed ring manager; exposes one DMA channel with `DMA_INTERRUPT`, `DMA_MEMCPY`, `DMA_XOR`, and `DMA_PQ`.
- Key symbols/config: `struct sba_device` holds derived HW limits from DT-compatible version (`SBA_VER_1`/`_2`), preallocated coherent response/command pools, and request state lists; `struct sba_request` carries chained subrequests plus `brcm_message`/`dma_async_tx_descriptor`; command encoding is centralized in `sba_cmd_enc()` and the `sba_fillup_*_msg()` helpers.
- Dependencies/integration/risk: depends on the mailbox framework, Broadcom message ABI (`linux/mailbox/brcm-message.h`), RAID6 Galois tables, and core DMAengine cookie/callback helpers; large transfers are split into `hw_buf_size` chunks and chained so completion only fires when `next_pending_count` reaches zero; main study risks are fence/list-state interactions, mailbox backpressure (`sba_alloc_request()` only peeks and returns `NULL` on exhaustion), and the slow-path PQ generation for coefficients exceeding hardware limits.
