# Research: sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mr.c

Source group: `group-002003-ea9d4fa4ae75`
Grouped report: `Docs/researches/groups/group-002003-ea9d4fa4ae75_research.md`

## `sources/bpf-next/drivers/infiniband/hw/mthca/mthca_mr.c`
- Purpose: manages memory regions and memory translation tables, including MTT buddy allocation, MPT programming, FMR-specific write paths, and MR table initialization.
- Important symbols: `struct mthca_mtt`, packed `struct mthca_mpt_entry`, buddy helpers `mthca_buddy_*`, `mthca_alloc_mtt()` / `mthca_write_mtt()` / `mthca_free_mtt()`, key conversions for Tavor vs Arbel, and `mthca_mr_alloc*()` / `mthca_free_mr()`.
- Dependencies: memfree tables (`mthca_table_get_range`, `mthca_table_find`), firmware commands (`WRITE_MTT`, `SW2HW_MPT`, `HW2SW_MPT`), PCI BAR remap for Tavor FMR, and allocator state in `dev->mr_table`.
- Integration role: underpins DMA MR, user MR, privileged no-translation PD MR, and QP/CQ/SRQ buffer registration elsewhere in the driver.
- Risks: multiple hardware modes diverge significantly: mailbox `WRITE_MTT`, direct MMIO Tavor FMR writes, and memfree Arbel page-local writes; key byte-swizzling and Sinai optimization make correctness very device-specific.
- Study notes: `mthca_write_mtt_size()` encodes an important hardware rule difference: Arbel FMR MTTs must fit within one page, while generic path chunks writes for mailbox efficiency.
