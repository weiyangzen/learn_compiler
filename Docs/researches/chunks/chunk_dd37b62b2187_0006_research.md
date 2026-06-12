# Chunk Research: chunk_dd37b62b2187_0006

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_sh_mask.h`
Line range: 12401-14902

## Scope

This chunk is a middle slice of the generated GC 10.3.0 shift/mask header for AMD GPU registers. It is preprocessor-only data: no functions, structs, enums, inline helpers, or executable C statements are defined here.

The range starts inside the tail of `GCVM_CONTEXT15_CNTL`, containing only the final execute-fault masks for that register, then covers register field definitions for GCVM context disabling, VM invalidation engines, GCVM page table address programming, shared GCMC VM aperture controls, GCEA arbitration controls, TCP/TCI cache status controls, and the beginning of shader-stage SPI program/user-data fields. It ends after only the first `SPI_SHADER_REQ_CTRL_VS__SOFT_GROUPING_EN__SHIFT` definition, so the rest of `SPI_SHADER_REQ_CTRL_VS` is outside this chunk.

## APIs And Data Defined

- The public API is a large set of `#define` constants named as `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These constants are consumed by AMDGPU register helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and generated register offset macros from the matching offset header.
- `GCVM_CONTEXTS_DISABLE` exposes one disable bit per VM context 0-15.
- `GCVM_INVALIDATE_ENG0..17_SEM`, `GCVM_INVALIDATE_ENG0..17_REQ`, `GCVM_INVALIDATE_ENG0..17_ACK`, and per-engine address-range registers define the VM TLB/cache invalidation interface. Request fields include per-VMID invalidate bits, flush type, L2 PTE/PDE invalidation, L1 PTE invalidation, protection-fault-status clearing, request logging, and 4K-page-only invalidation.
- `GCVM_CONTEXT0..15_PAGE_TABLE_BASE_ADDR`, `START_ADDR`, and `END_ADDR` expose the low/high halves of page-directory entries and logical page-number ranges for each VM context.
- `GCVM_L2_PER_PFVF_PTE_CACHE_FRAGMENT_SIZES` plus per-context variants define small-page and big-page L2 PTE cache fragment sizes and bank selection.
- `gc_gcvmsharedpfdec` and `gc_gcvmsharedvcdec` blocks cover GCMC VM MMIO/PCI/DRAM apertures, framebuffer and AGP ranges, system aperture defaults, L1 TLB mode bits, local HBM address locking, XGMI local framebuffer sizing, PF/VF reset/active-function fields, and no-allocate controls.
- `gc_gceadec` covers GCEA client arbitration: DRAM and IO client-ID-to-group maps for read/write paths, group-to-VC maps, lazy request accumulation, CAM depth/reorder controls, burst limits, priority aging/queueing/fixed/urgency coefficients, urgency masking for CID0-31, and quantum thresholds.
- `gc_tcdec` covers TCP/TCI cache controls and status: TCP invalidate start bit, busy bits for TCP subunits, EDC counters, TCI busy status, FIFO/RAM depth fields, and L1 invalidation/TCA credit controls.
- `gc_shdec` begins shader-program fields for pixel and vertex stages. Visible PS and VS fields include CU enable masks, checksums, program base address low/high pieces, resource register fields for VGPR/SGPR allocation, priority, float mode, scratch/trap/exception settings, user SGPR count, LDS/stream-out or collision controls, shared VGPR count, 32 user-data registers per stage, shader request control, and PS/VS accumulation contribution fields.

## Control Flow

There is no direct runtime control flow in this chunk. The macros influence control flow indirectly when driver code builds register values and polls hardware status:

1. A GC 10.3.x source includes the matching offset and shift/mask headers.
2. Code reads or initializes a 32-bit register value.
3. `REG_SET_FIELD(value, REGISTER, FIELD, field_value)` or similar token-pasting helpers use the `__SHIFT` and `_MASK` constants from this chunk.
4. The computed register value is written through SOC15 MMIO helpers, or a read value is decoded with the same field definitions.

Important consuming flows include GPU VM invalidation, graphics hub L1 TLB setup, page-table context programming, PF/VF virtualization resets, memory aperture setup, cache invalidation/status polling, and shader program resource programming.

## State And Data Effects

- The chunk itself has no mutable state and performs no reads or writes.
- The constants encode hardware register bit layouts. Consumers mutate GPU hardware state by writing values assembled with these masks and shifts.
- GCVM fields affect VM context enable/disable state, page table base/start/end state, TLB/PTE/PDE invalidation requests, acknowledge polling, and optional protection-fault-status clearing/logging.
- GCMC shared VM fields affect system aperture behavior, AGP/framebuffer ranges, memory type behavior, direct system access, local HBM locks/ranges, XGMI local framebuffer partitioning, PF/VF active/reset state, and no-allocate policy.
- GCEA fields affect request grouping, virtual-channel assignment, combining/lazy flush behavior, arbitration priority, aging, urgency, and quantum thresholds for DRAM and IO read/write traffic.
- TCP/TCI fields affect cache invalidation control and expose busy/error-counter state used by cache or debug flows.
- SPI shader fields affect shader stage execution resources: program address, register allocation, exception/trap handling, scratch and LDS behavior, user SGPR/user-data payloads, CU enablement, wave limits, and scheduler/request throttling.

## Dependencies

- The matching register offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_3_0_offset.h`; it supplies the `mm...`/`reg...` register addresses paired with this chunk's field masks.
- Direct include users include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v2_1.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gfx_v10_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/sdma_v5_2.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_sdma.c`, and `sources/linux/drivers/gpu/drm/amd/pm/swsmu/smu11/vangogh_ppt.c`.
- VM invalidation fields from `GCVM_INVALIDATE_ENG0_REQ` are used by GFXHUB implementations to construct invalidation requests with `PER_VMID_INVALIDATE_REQ`, `FLUSH_TYPE`, `INVALIDATE_L2_PTES`, `INVALIDATE_L2_PDE0..2`, `INVALIDATE_L1_PTES`, and `CLEAR_PROTECTION_FAULT_STATUS_ADDR`.
- `GCMC_VM_MX_L1_TLB_CNTL` fields are used in GFXHUB setup/teardown paths and IMU golden-register tables to configure or override L1 TLB behavior.
- Consumers depend on common AMDGPU bitfield macros, especially `REG_SET_FIELD` and `REG_GET_FIELD`, which assume the exact generated naming convention `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.

## Risks And Invariants

- The main invariant is exact register-map fidelity. A single wrong shift or mask can silently write the wrong hardware bits.
- The chunk starts and ends mid-register. `GCVM_CONTEXT15_CNTL` shift definitions and most masks precede this range, while most `SPI_SHADER_REQ_CTRL_VS` fields follow it.
- Repeated engine and context families must remain numerically regular but not conflated. `GCVM_INVALIDATE_ENG0..17` share field layouts, while page-table context registers repeat for contexts 0-15.
- `GCVM_INVALIDATE_ENG*_REQ` and `ACK` fields coordinate a hardware handshake. Incorrect per-VMID masks, semaphore fields, or ack polling masks can cause stale translations, hangs, or missed invalidation completion.
- Address fields are split across low/high registers and often represent page numbers rather than byte addresses. Consumers must preserve the hardware-defined alignment and high-bit width.
- Virtualization fields such as PF/VF reset and active-function masks are security-sensitive; incorrect masks could affect the wrong function or break SR-IOV isolation.
- GCEA arbitration masks are dense and repetitive. Copy/paste mistakes in CID-to-group, urgency masking, or threshold fields may compile cleanly but produce memory traffic starvation or priority inversions.
- Shader resource masks define architectural ABI between command submission/compiler output and hardware. Wrong VGPR/SGPR/user-SGPR/exception fields can lead to shader launch failures, traps, or corrupt execution.
- Generated comments such as `// addressBlock: ...` are useful structural markers but are not preprocessor directives; consumers depend on macro names and values, not these comments.

## Unresolved Cross-Chunk References

- The full `GCVM_CONTEXT15_CNTL` field definition begins before line 12401.
- The rest of `SPI_SHADER_REQ_CTRL_VS` and following VS shader fields begin after line 14902.
- Absolute register addresses and base indexes are in the matching offset header, outside this chunk.
- The surrounding include guard, top license, and closing `#endif` are outside this range.
- Runtime behavior is implemented in AMDGPU GFXHUB, SDMA, KFD, PM/SMU, shader setup, and register-access code outside this chunk.
- The hardware source database or generator for this register header is not visible here, so field value authority must be verified against generated ASIC register data rather than inferred from this slice alone.
