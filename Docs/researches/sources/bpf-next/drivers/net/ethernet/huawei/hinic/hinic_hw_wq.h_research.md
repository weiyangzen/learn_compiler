# Research: sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.h

Source group: `group-002470-e4a51a0dd486`
Grouped report: `Docs/researches/groups/group-002470-e4a51a0dd486_research.md`

## `sources/bpf-next/drivers/net/ethernet/huawei/hinic/hinic_hw_wq.h`
- Purpose: declares the core queue storage structs and exported APIs for queue-set allocation and generic WQE access.
- Important symbols: `struct hinic_wq` tracks queue geometry, page/block placement, shadow buffers, and atomic producer/consumer accounting. `struct hinic_wqs` represents a pool of DMA pages subdivided into fixed blocks; `struct hinic_cmdq_pages` is the command-queue-specific variant.
- Dependencies: includes `hinic_hw_if.h` for hardware interface ownership and `hinic_hw_wqe.h` for the generic `struct hinic_hw_wqe` union returned by accessors.
- Integration role: this header is shared by SQ/RQ/CMDQ layers, giving them a common allocator and cursor model instead of queue-specific storage code.
- Risks: the API exposes raw indices and pointers, so misuse is easy. `block_vaddr` is typed as `u64 *` because it stores hardware-visible 64-bit addresses, which is easy to confuse with actual queue memory.
- Study notes: `delta` is the free-space/used-space counter that drives both producer and consumer fast paths; understanding its invariant is key to reading TX/RX code.
