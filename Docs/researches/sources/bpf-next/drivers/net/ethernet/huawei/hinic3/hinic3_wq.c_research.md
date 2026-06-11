# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_wq.c

Source group: `group-002472-c92a075e2d22`
Grouped report: `Docs/researches/groups/group-002472-c92a075e2d22_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic3/hinic3_wq.c`
- **Purpose:** Core work-queue allocator and CLA mapping implementation.
- **Important symbols/config:** `hinic3_wq_create()`, `hinic3_wq_destroy()`, `hinic3_wq_reset()`, `hinic3_wq_get_multi_wqebbs()`, `hinic3_wq_is_0_level_cla()`. Supports direct single-page mapping or one-level indirect page-table mapping.
- **Dependencies/integration:** Builds on queue-page helpers and exports WQ storage used by SQ/RQ creation in NIC I/O code.
- **Risks/study notes:** `wq_block_vaddr` stores DMA page addresses in big-endian (`cpu_to_be64`), an ABI detail worth checking against firmware docs. Depth and element size must be powers of two.
