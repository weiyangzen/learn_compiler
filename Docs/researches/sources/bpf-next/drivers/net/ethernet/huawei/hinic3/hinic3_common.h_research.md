# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_common.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_common.h`
- Purpose: declares shared minimal common types and helpers for hinic3.
- Important symbols: `HINIC3_MIN_PAGE_SIZE`, `struct hinic3_dma_addr_align`, `enum hinic3_wait_return`, `struct hinic3_sge`, and inline `hinic3_set_sge`.
- Dependencies: only needs `<linux/device.h>`, which keeps it broadly reusable across hinic3 subsystems.
- Integration role: this is the low-level common vocabulary for DMA-aligned memory and simple SGEs used by command queues and likely data queues elsewhere in the driver.
- Risks: `hinic3_set_sge` takes `__le32 len`, so callers must supply already-endian-correct lengths; that is easy to miss if mixing host-endian integers and preformatted command structures.
- Study notes: this header is small but foundational. The SGE format and wait-state enum show the style of hinic3’s hardware contract: explicit endian types and polled completion helpers.
