# Research: sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_alloc.h

Source group: `group-002486-f3fefd69e9fd`
Grouped report: `Docs/researches/groups/group-002486-f3fefd69e9fd_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/i40e/i40e_alloc.h`
- Purpose: small allocation interface for driver-managed DMA and regular virtual memory.
- Important symbols/configuration: `struct i40e_dma_mem` tracks CPU VA, DMA PA, and size; `struct i40e_virt_mem` tracks non-DMA allocations. Function prototypes expose allocate/free pairs for each.
- Dependencies: only `linux/types.h` here plus opaque `struct i40e_hw`; implementation details live elsewhere.
- Integration role: gives the rest of the driver a stable allocator API decoupled from raw kernel allocation primitives.
- Risks: ownership and lifetime are entirely by convention in callers; DMA allocations also depend on correct `size` and `alignment` arguments and symmetric free paths.
- Study notes: this file is interface-only. To understand actual behavior, trace the implementations of `i40e_allocate_dma_mem` / `i40e_free_dma_mem` and see how queue/NVM/AdminQ code uses these wrappers.
