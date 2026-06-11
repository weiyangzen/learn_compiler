# Research: sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_osdep.h

Source group: `group-002492-aa974734c119`
Grouped report: `Docs/researches/groups/group-002492-aa974734c119_research.md`

## `sources/bpf-next/drivers/net/ethernet/intel/iavf/iavf_osdep.h`
- Purpose: Linux OS-abstraction layer for MMIO access, flush semantics, DMA/virtual memory wrappers, and debug logging helpers used by shared driver code.
- Important symbols:
  - `wr32/rd32`, `wr64/rd64`: register access macros over `hw->hw_addr`.
  - `iavf_flush(a)`: read from `IAVF_VFGEN_RSTAT` to flush posted writes.
  - `struct iavf_dma_mem`, `struct iavf_virt_mem`: canonical allocation descriptors shared with lower-level code.
  - `iavf_allocate_dma_mem(...)`: macro forwarding to Linux-specific `iavf_allocate_dma_mem_d`.
  - `iavf_debug(...)`: debug-mask-gated `pr_info` logger annotated with bus/device/function.
- Dependencies/configuration:
  - Includes Linux ethernet/VLAN/TCP/PCI/types headers and `io-64-nonatomic-lo-hi.h` for 64-bit MMIO compatibility on 32-bit kernels.
- Integration role:
  - This is the thin portability boundary between shared Intel VF code and Linux kernel primitives.
- Risks:
  - Register helpers are raw macros with no type safety.
  - `iavf_debug` is `pr_info`-based, so verbose masks can generate substantial log noise.
- Study notes:
  - Small file, but it defines the conventions used throughout the driver for register IO and memory object layout.
