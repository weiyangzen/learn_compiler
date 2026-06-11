## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield header for GC 9.0. It defines `#define` constants for register field shifts and masks, with no functions or types. The visible range covers VM context control, VM invalidation engines, memory-controller VM aperture registers, TCP/TCC/TCA cache controls, and the beginning of shader-program resource registers.

Important symbol groups:

- `VM_CONTEXT4_CNTL` through `VM_CONTEXT15_CNTL`: per-VMID context control fields for enabling contexts, page table depth/block size, retry behavior, and protection fault interrupt/default handling for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`: bitmask to disable contexts 0-15.
- `VM_INVALIDATE_ENG{0..17}_SEM`, `_REQ`, `_ACK`, `_ADDR_RANGE_LO32`, `_ADDR_RANGE_HI32`: TLB/cache invalidation engine controls. Request fields include per-VMID invalidation bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and protection fault address clearing. ACK fields mirror per-VMID completion and semaphore status.
- `VM_CONTEXT{0..15}_PAGE_TABLE_BASE_ADDR_{LO32,HI32}`: full-width low/high page directory entry fields.
- `VM_CONTEXT{0..15}_PAGE_TABLE_START_ADDR_*` and `_END_ADDR_*`: logical page-number bounds, with low 32-bit fields and high 4-bit fields.
- `MC_VM_*`: VM aperture/framebuffer/AGP/MMIO/top-of-DRAM/cacheable/local-HBM address controls, including `MC_SHARED_VIRT_RESET_REQ` for VF/PF reset request bits.
- `TCP_*`, `TC_CFG_*`, `TCI_*`, `TCC_*`, `TCA_*`: texture/cache pipeline control, status, invalidation, steering, address hashing, cache policy, EDC counters, error-injection/DSM controls, writeback invalidate, soft reset, and burst control.
- `SPI_SHADER_*_PS` and `SPI_SHADER_*_VS`: shader program resource, program address, and user data field masks for pixel and vertex shader stages. The chunk ends mid-definition at `SPI_SHADER_PGM_RSRC2_VS__SO_BASE3_EN_MASK`.

Dependencies are purely preprocessor-level. Consumers must combine these masks/shifts with register address definitions from companion headers and register read/write helpers elsewhere. The `L` suffix makes constants long integer literals, which matters for C preprocessor arithmetic but still represents 32-bit register fields here.

Integration role: this header is ABI/binary-tooling relevant because these constants encode hardware register layouts. Driver code, debug tooling, command submission setup, VM programming, cache invalidation, and shader register programming depend on exact bit positions.

Risks:

- Off-by-one or copied mask errors would directly program incorrect hardware bits.
- Many repeated per-context/per-engine blocks invite mechanical duplication mistakes; changes should be generated or diffed against authoritative register specs.
- Some masks use full-width values like `0xFFFFFFFFL`; care is needed with signedness and 32/64-bit host assumptions.
- The visible chunk is partial, so include guards, license, register addresses, and later shader fields are not visible here.

Study notes: read this as a hardware register map, not algorithmic code. The main pattern is `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`; values are intended for extracting or composing fields with shifts and masks. The VM invalidation and page table context blocks are the most relevant to memory-management behavior, while the TCP/TCC/TCA blocks describe cache control and diagnostics.
