# Research: sources/bpf-next/drivers/gpu/drm/radeon/ni_dma.c

Source group: `group-001780-1e637ddb1b6a`
Grouped report: `Docs/researches/groups/group-001780-1e637ddb1b6a_research.md`

## `sources/bpf-next/drivers/gpu/drm/radeon/ni_dma.c`
- Purpose: asynchronous DMA engine support for Cayman+ class parts, including both DMA engines, ring pointer handling, IB submission, VM page-table updates, and lockup detection.
- Important symbols/configuration: `cayman_dma_get_rptr()`/`get_wptr()`/`set_wptr()` translate between hardware byte-addressed ring pointers and software dword pointers; `cayman_dma_ring_ib_execute()` enforces the DMA IB 8-DW alignment rule and optionally writes back `next_rptr`; `cayman_dma_resume()` configures ring base/size, writeback addresses, IB enablement, and tests both engines.
- VM update helpers: `cayman_dma_vm_copy_pages()`, `cayman_dma_vm_write_pages()`, and `cayman_dma_vm_set_pages()` generate DMA packets for PTE/PDE updates, choosing copy vs manual writes vs physically contiguous fill patterns. `cayman_dma_vm_pad_ib()` pads IBs to an 8-DW boundary. `cayman_dma_vm_flush()` uses SRBM write/read packets to update the PD base and invalidate VM context TLBs.
- Dependencies: relies on Radeon ring infrastructure, DMA packet macros, VM/PTE flag definitions, `nid.h` register constants, and `cayman_gpu_check_soft_reset()` from `ni.c`.
- Integration role: called from the main NI bring-up/shutdown path (`cayman_startup()`, `cayman_suspend()`, `cayman_fini()` in `ni.c`) and from VM management paths that need GPU-side page table writes.
- Risks: the code assumes strict packet-size and alignment constraints (`0xFFFFE` chunk limit, IB end at 8-DW boundary); breaking those invariants will corrupt DMA submission. Engine 0/1 handling is duplicated by ring index and register offset, so changes must stay symmetric.
- Study notes: the most important mental model is that software ring pointers are in dwords while hardware registers store byte offsets with a `0x3fffc` mask. The VM helper trio is a good entry point for understanding how Radeon uses DMA to maintain page tables.
