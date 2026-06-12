# Chunk Research: chunk_0f3256001b5e_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h`
Line range: 1-2499

## Scope

This chunk is the first 2499 lines of `gc_9_4_3_offset.h`, a generated-style AMDGPU graphics-core register offset header for GC 9.4.3. It begins with the AMD permissive license and include guard `_gc_9_4_3_OFFSET_HEADER`, then declares preprocessor constants for register offsets and register base-index selectors.

The visible range contains 2394 `#define reg...` lines. Each actual register macro is normally paired with a `<register>_BASE_IDX` macro. All visible base indices are `0` except `regGCEA_ICG_CTRL_BASE_IDX`, which is `1` in the `xcd0_gc_ea_pwrdec` block.

The range ends in the middle of the `xcd0_gc_shdec` shader register block at `regSPI_SHADER_USER_DATA_LS_13`. The remaining LS user-data registers and later shader registers continue after this chunk.

## APIs And Data Defined

This header exposes compile-time register-address APIs consumed by AMDGPU code through macros such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, and `SOC15_REG_ENTRY_STR`. The macros define register offsets relative to the GC hardware IP register mapping, plus a base-index selector used by the SOC15 register access layer.

Visible address blocks:

- `xcd0_gc_grbmdec`, base address `0x8000`, lines 28-119: GRBM control/status, soft reset, trap/error, scratch, fence, IOV, and RSMU-facing registers from `regGRBM_CNTL` through `regVIOLATION_DATA_ASYNC_VF_PROG`.
- `xcd0_gc_cpdec`, base address `0x8200`, lines 120-269: command processor CPC/CPF/ME/MEC status, stalls, ring read pointers, queue thresholds, debug, command-index/data, and private violation registers.
- `xcd0_gc_padec`, base address `0x8800`, lines 270-395: VGT/IA/WD/PA setup, FIFO, primitive config, UTCL1, binning, trap screen, and raster/scissor enhancement registers.
- `xcd0_gc_sqdec`, base address `0x8c00`, lines 396-749: SQ/SQC/LDS configuration, shader memory bases/config, interrupt/debug, UTCL1, shader trap/TBA/TMA, indirect-index/data, instruction category aliases, thread trace words, resource descriptor words, and EDC/error status registers.
- `xcd0_gc_shsdec`, base address `0x9000`, lines 750-913: SX/SPI shader frontend status, max wave IDs, EDC/error status, lifetime counters, load-balance counters, GDS/SX buffer sizes, trap screen, and related debug registers.
- `xcd0_gc_tpdec`, base address `0x9400`, lines 914-961: TD and TA control/status, power, scratch, DSM, and EDC registers.
- `xcd0_gc_gdsdec`, base address `0x9700`, lines 962-999: GDS config/status, protection faults, EDC, DSM, WD CSB, and CE/UE status.
- `xcd0_gc_rbdec`, base address `0x9800`, lines 1000-1173: DB/CB/GB render-backend debug, cache, depth/fifo/DFSM, backend disable/redundancy, tile modes, macrotile modes, DCC config, and GC user RB controls.
- `xcd0_gc_ea_gceadec`, base address `0xa800`, lines 1174-1309: GCEA DRAM and IO client/group/VC mapping, priority, urgency, quantization, SDP arbitration, credits/reserves, latency sampling, and perf counter config.
- `xcd0_gc_ea_gceadec2`, base address `0x9c00`, lines 1310-1363: GCEA perf result control, MAM, UE/CE status, DSM, TCC/XBR credits, probe, error, SDP backdoor credits, and enable controls.
- `xcd0_gc_ea_pwrdec`, base address `0x3c000`, lines 1364-1369: single `regGCEA_ICG_CTRL` register using base index `1`.
- `xcd0_gc_rmi_rmidec`, base address `0x9e00`, lines 1370-1429: RMI general/subblock status, xbar, demux, UTCL1, formatter, scoreboard, arbitration, clock, XNACK, and spare registers.
- `xcd0_gc_utcl2_atcl2dec`, base address `0xa000`, lines 1430-1481: ATC L2 control/status, cache data, power/clock, cache DSM, MM group RT class, and L2 CE/UE error status.
- `xcd0_gc_utcl2_vml2pfdec`, base address `0xa080`, lines 1482-1591: VM L2 control/status, dummy page fault, protection fault, XNACK, TLB routing, fault defaults, VMID, and UTCL2 error/EDC status.
- `xcd0_gc_utcl2_vml2vcdec`, base address `0xa180`, lines 1592-2001: VM context control for contexts 0-15, invalidate engine semaphore/request/ack registers for engines 0-17, invalidate address ranges, page table base/start/end registers for contexts 0-15.
- `xcd0_gc_utcl2_vmsharedpfdec`, base address `0xa500`, lines 2002-2053: shared MC VM MMIO, FB offset, AGP base/top/bot, context aperture defaults, system aperture, fault default address, and host mapping.
- `xcd0_gc_utcl2_vmsharedvcdec`, base address `0xa570`, lines 2054-2073: MC VM FB location/agp/top/bottom and L1 TLB control.
- `xcd0_gc_utcl2_l2tlbdec`, base address `0xa5b0`, lines 2074-2087: L2 TLB status and GPUVA/VMID translation assist request/response registers.
- `xcd0_gc_tcdec`, base address `0xac00`, lines 2088-2213: TCP/TCA/TCC invalidation, status, steering, latency, debug, power, DSM, address config, UTCL1, EDC, perf counter, and TCC CE/UE status.
- `xcd0_gc_shdec`, base address `0xb000`, lines 2214-2499: beginning of shader program/resource/user-data register offsets for PS, VS, GS/ES, and HS/LS. This chunk includes PS and VS user-data arrays 0-31, ES user-data 0-31, and LS user-data 0-13.

## Control Flow

There is no executable control flow in this chunk. The only preprocessor control is the include guard.

Runtime control flow is indirect: driver code includes this header, selects a register macro, and passes it to SOC15 register helpers. For example, `gfx_v9_4_3.c` includes this header and uses `SOC15_REG_ENTRY_STR(GC, 0, regGRBM_STATUS)` and similar entries to build GC diagnostic register lists. `gfxhub_v1_2.c` includes it and writes VM context page table registers using `WREG32_SOC15_OFFSET(GC, GET_INST(GC, i), regVM_CONTEXT0_PAGE_TABLE_BASE_ADDR_LO32, hub->ctx_addr_distance * vmid, ...)`.

The address-block comments provide human-readable grouping only; C code sees a flat macro namespace. Contiguous register arrays such as VM contexts, invalidate engines, tile modes, perf counters, and shader user-data registers are represented as individually named macros rather than generated loops.

## State And Data Effects

This chunk declares no storage and mutates no state by itself. The state effect appears when consumers use the constants for MMIO register reads and writes.

The offsets are hardware-facing ABI data. A wrong value can redirect a read/write to the wrong GC register, affecting GPU reset/status reporting, command processor queues, shader programming, VM page table setup, cache/TLB invalidation, error reporting, power/clock controls, render backend configuration, or performance counters.

Several visible registers are status or error reporting surfaces (`*_STATUS`, `*_BUSY_STAT`, `*_STALLED_STAT*`, `*_ERR_STATUS_*`, `*_EDC_*`, `*_PROTECTION_FAULT*`). Others are active controls (`*_CNTL`, `*_CONFIG`, `*_ENABLE`, invalidate request/semaphore/ack, page-table base/start/end, shader program/user-data). Consumers must distinguish read-only/status semantics from write/control semantics using the corresponding mask/default headers and hardware documentation; this offset header alone does not encode access permissions.

## Dependencies

- Direct consumers found in this tree include `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_4_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_2.c`.
- Consumers typically include the paired `gc/gc_9_4_3_sh_mask.h` header for field masks and shifts. This offset header only names register addresses; it does not define bitfields.
- Register access depends on AMDGPU/SOC15 helpers and instance selection macros, including `SOC15_REG_OFFSET`, `SOC15_REG_ENTRY_STR`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_OFFSET`, `GET_INST`, and XCC/GC instance handling.
- Many names mirror related ASIC headers such as `gc_9_4_2_offset.h` and later GC headers. Cross-ASIC code relies on consistent macro names while the numeric offsets may differ.
- The authoritative source for these offsets is outside this chunk, likely AMD hardware register generation data or specifications.

## Risks And Invariants

- The header is a single global macro namespace. Duplicate names across included ASIC headers would collide, so compilation units must include the offset header matching the selected ASIC implementation.
- The macro values are offsets, not complete physical addresses. SOC15 helpers add hardware-IP, instance, and base-index information. Bypassing those helpers or treating these values as full addresses would be incorrect.
- `regGCEA_ICG_CTRL_BASE_IDX` is the only visible base index `1`; all other visible base-index macros are `0`. Code assuming all GC 9.4.3 offsets use base index 0 would mishandle this power-decoder register.
- Some macros intentionally alias the same offset: `regCP_RB0_RPTR` and `regCP_RB_RPTR` both map to `0x01c0`; 38 SQ instruction-category register names map to `0x037f`; 15 first-word SQ thread-trace names map to `0x03b0`; six second-word/thread-exec names map to `0x03b1`. These aliases look like duplicate data but likely represent alternate semantic views of the same decoded register.
- The visible VM invalidate and context tables are regular sequences. Off-by-one edits in these generated series would break VMID/context or invalidation-engine routing and can cause hangs or stale translations.
- The chunk boundary is not semantically complete: `xcd0_gc_shdec` and the LS user-data register sequence continue immediately after line 2499.
- Since this is generated-style hardware ABI data, manual refactoring is high risk. Formatting or renaming can break driver code that expects exact macro names.

## Unresolved Cross-Chunk References

- The remainder of `xcd0_gc_shdec` continues after this range, starting with `regSPI_SHADER_USER_DATA_LS_14` at line 2500 and continuing through more LS/HS and later shader-stage registers.
- The closing include guard is outside this chunk, so this range alone is not a complete standalone header.
- Many registers in this offset header require bitfield definitions from `gc_9_4_3_sh_mask.h`, which is outside this chunk.
- Runtime behavior depends on SOC15 access helpers and the GC 9.4.3 driver files that include this header; this chunk shows only the register constants, not the call-site policy for reading or writing them.
- Cross-ASIC consistency with adjacent `gc_9_4_2_offset.h` and later GC offset headers is visible but not fully resolved in this range.
