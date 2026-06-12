# Chunk Research: chunk_430c2a4d27a8_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`
Line range: 7184-9641

## Scope

This chunk is a generated-style register field header segment for AMD GC 9.0 shader/memory/cache hardware. It contains preprocessor macros only: 2,137 `#define` entries, split between 1,066 `__SHIFT` macros and 1,073 `_MASK` macros. There are no C functions, structs, enums, runtime variables, or executable statements in this range.

The visible line range starts in the middle of the `VM_CONTEXT4_CNTL` register field list and ends in the middle of the `SPI_SHADER_PGM_RSRC2_VS` field list.

## APIs And Data Surface

The public API of this chunk is macro names consumed by AMDGPU register programming code. The naming convention is consistent:

- `<REGISTER>__<FIELD>__SHIFT` gives the least-significant bit position for a field.
- `<REGISTER>__<FIELD>_MASK` gives the bit mask for the same field.

Major macro groups visible in this chunk:

- `VM_CONTEXT4_CNTL` tail and complete `VM_CONTEXT5_CNTL` through `VM_CONTEXT15_CNTL` definitions. These expose per-VMID context enable, page table depth/block size, retry behavior, and protection-fault interrupt/default controls for range, dummy page, PDE0, valid, read, write, and execute faults.
- `VM_CONTEXTS_DISABLE`, with one disable bit per context 0-15.
- `VM_INVALIDATE_ENG0_*` through `VM_INVALIDATE_ENG17_*` groups, covering invalidate semaphores, requests, acknowledgements, and address range low/high registers. Request fields cover per-VMID invalidation, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, and protection fault status address clearing.
- `VM_CONTEXT0_*` through `VM_CONTEXT15_*` page table base/start/end address macros. Base address low/high fields are full 32-bit page-directory-entry halves; start/end fields expose low 32 logical page bits plus 4 high bits.
- `gc_utcl2_vmsharedpfdec` and `gc_utcl2_vmsharedvcdec` address blocks for MC VM apertures, MMIO/TOM/FB/AGP ranges, system aperture defaults, steering, reset request, HBM ranges, APT control, and MX L1 TLB control.
- `gc_tcdec` texture/cache block macros for TCP invalidation/status/control, channel steering, address config, credit/hash/EDC counters, TC L1/L2 load/store/atomic policy tables, TCI/TCC/TCA status/control/EDC/DSM/error-injection controls, and burst configuration.
- `gc_shdec` shader block macros for PS and VS program resource registers, shader program base registers, PS user data registers 0-31, late allocation, and the visible prefix of `SPI_SHADER_PGM_RSRC2_VS`.

## Control Flow

There is no runtime control flow. Inclusion of this header contributes constants to compilation units. Downstream control flow appears when driver code builds register values by shifting field values by `__SHIFT`, masking with `_MASK`, reading status bits, or polling acknowledgement/status fields such as `VM_INVALIDATE_ENGx_ACK`, `TCP_STATUS`, `TCI_STATUS`, and `TCC_WBINVL2`.

The logical programming sequences implied by the fields are:

- VM context setup: write `VM_CONTEXTx_CNTL`, page table base/start/end registers, and optionally `VM_CONTEXTS_DISABLE`.
- VM/TLB invalidate sequence: acquire/use `VM_INVALIDATE_ENGx_SEM`, write `VM_INVALIDATE_ENGx_REQ`, optionally bound invalidation with `VM_INVALIDATE_ENGx_ADDR_RANGE_*`, then poll `VM_INVALIDATE_ENGx_ACK`.
- Cache/TCP/TCC/TCA management: write invalidate/control registers, read busy/done/status/EDC counters, and configure cache policies or diagnostic/error-injection controls.
- Shader stage setup: write PS/VS program base and resource registers, then write PS user data payload registers.

## State

This chunk defines hardware register state bit layouts, not software state. The state represented includes:

- Per-VM context enablement, page table shape, fault retry policy, and fault response policy.
- VM invalidation engine semaphore, request, acknowledgement, and address-range state for engines 0-17.
- Per-context page table base/start/end address state for contexts 0-15.
- Memory controller and VM aperture state for MMIO, DRAM, framebuffer, AGP, HBM, system aperture, APT, and L1 TLB controls.
- Texture/cache state such as TCP busy flags, channel steering, cache hash/address config, credit limits, L1/L2 cache policies, volatile settings, TCC/TCA controls, EDC counters, and diagnostic/error-injection knobs.
- Shader PS/VS program resource state, program memory base fields, late allocation limit, and 32 PS user data registers.

All values are compile-time integer constants, mostly 32-bit masks with `L` suffixes. No storage is allocated by this chunk.

## Dependencies

This header segment depends on the C preprocessor and on consumers knowing the corresponding register addresses from sibling generated headers, typically `gc_9_0_sh.h` or related AMDGPU ASIC register address headers. The macros in this chunk only describe bit fields; they do not identify MMIO addresses by themselves.

Downstream users likely depend on common AMDGPU register helpers/macros to compose fields, such as shift/mask helper idioms and read/write register wrappers. Those helpers are outside this chunk.

The address block comments (`gc_utcl2_vmsharedpfdec`, `gc_utcl2_vmsharedvcdec`, `gc_tcdec`, `gc_shdec`) imply dependency on the larger generated register database layout. The comments are not consumed by C, but they group the API surface for readers and code generators.

## Risks

- The chunk boundaries split complete register definitions. `VM_CONTEXT4_CNTL` is missing its leading field shifts in this chunk, and `SPI_SHADER_PGM_RSRC2_VS` is missing trailing masks after `SO_EN_MASK`. Any per-chunk analysis or code generation must merge adjacent chunks before treating these registers as complete.
- Many register families are mechanically repeated across contexts or engines. A single typo in a generated mask/shift would be hard to catch visually because neighboring definitions are nearly identical.
- Several fields are control or diagnostic/error-injection fields (`*_ENABLE_ERROR_INJECT`, `*_IRRITATOR_*`, reset, invalidate, disable, protection fault controls). Incorrect use can affect cache coherency, VM fault behavior, or hardware diagnostic paths.
- Masks with high bits set, such as `0x80000000L`, rely on consumer code using unsigned-safe operations where needed. Signed `long` width and sign behavior can be a portability concern outside the kernel's expected build targets.
- The chunk has no semantic validation tying masks to shifts. Consumers must ensure field values are width-limited before shifting or composing register writes.

## Unresolved Cross-Chunk References

- Lines before 7184 contain the beginning of `VM_CONTEXT4_CNTL`, including its register comment and earlier `__SHIFT` fields (`ENABLE_CONTEXT`, `PAGE_TABLE_DEPTH`, and others). This chunk only sees the tail of that register.
- Lines after 9641 contain the rest of `SPI_SHADER_PGM_RSRC2_VS`, likely additional masks corresponding to visible shifts such as `EXCP_EN`, `PC_BASE_EN`, `DISPATCH_DRAW_EN`, `SKIP_USGPR0`, and `USER_SGPR_MSB`.
- Earlier/later chunks in the same file likely define related address macros and additional shader stages, VM context registers, and cache blocks needed to produce a complete per-file register map.
- Sibling register address headers are required to map these field masks to actual register offsets; this chunk alone cannot identify MMIO addresses.
