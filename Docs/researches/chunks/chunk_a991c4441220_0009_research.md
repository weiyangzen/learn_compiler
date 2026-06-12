# Chunk Research: chunk_a991c4441220_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 20305-22811

## Scope

This chunk is a middle slice of the generated GC 12.1.0 register shift/mask header. It contains only C preprocessor constants for register bit fields: `*_SHIFT` values and `*_MASK` values grouped by `//REGISTER_NAME` comments.

The requested range starts inside the prior `RLC_GFX_IH_CLIENT_SE_STAT_H` register group, showing only the final SE7 mask definitions from that group before the first complete local group, `RLC_GFX_IH_CLIENT_SDMA_STAT`. It ends inside the `GFX_IMU_SCRATCH_*` register sequence after the first two `GFX_IMU_SCRATCH_9` field definitions. The range has 2,507 lines, 2,148 `#define` lines, and 345 comment/address-block lines.

Major visible areas are:

- RLC interrupt-handler client status fields for SDMA, other/FED clients, 22-beat UTCL2 status, and arbiter grant state.
- RLC SPM indirect delay/block-enable registers, sample counters, SPM memory-client control, interrupt control/status/info fields, and SPM/SQTT mode bits.
- RLC LX6/Xtensa-style core control, status, firmware status/version, fault, interrupt-vector force/clear, interrupt muxing, and doorbell monitoring/range/control/status/data fields.
- RLC safe-mode, SMU message/command/argument, GPM/SRM command, IMU bootload address/size/misc/reset-vector fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_rlcsdec` RLC secure decode fields for exceptions, fences, clock/power gating, GPM, page-gating, interrupts, bootload status, idle/busy status, general scratch-style registers, GCR, UTCL2, IMU/RLC messaging, SDMA interrupts, IH/FED status, memory FED, and ROM/decoder end markers.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pfvfdec_rlc` PF/VF-facing RLC safe mode, SPM, CSIB, scheduler/EOF/spare interrupt, and VFI access fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pwrdec` clock-gating and power-control fields for GRBM/GLARB busy masks, CGTT clocks, ICG controls, HBM/LPDDR disables, and GLARB overrides.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_pspdec` and `cp_pspdec` fields for security/firewall/PSP debug and CP debug indexed data access.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_cpwd_ch_pwrdec` command-processor/CH clock-gating override fields.
- `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imudec` GFX IMU C2P message registers 0-47, message flags, access control, IRQ/mutexes, IMU/RLC command-data/status, SOC request/data/address, VF control, and scratch registers 0-9.

## APIs And Data Defined

- The public API is macro-only. Consumers include this file and use token-pasted names such as `RLC_RLCS_BOOTLOAD_STATUS__BOOTLOAD_COMPLETE_MASK` or `RLC_SPM_MC_CNTL__RLC_SPM_VMID__SHIFT`.
- Each field usually has a pair of macros: `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`. The shift is the low bit position; the mask is the field bitmask within a 32-bit MMIO register.
- Many single-field data registers expose full-width `DATA`, `CMD`, `STATUS`, `VERSION`, `FAULT_INFO`, or address fields with shift `0x0` and mask `0xFFFFFFFFL`.
- Repeated packed-status fields use regular bit layouts. For example, `RLC_GFX_IH_CLIENT_SDMA_STAT` packs SDMA0-SDMA3 in byte lanes, each with a four-bit buffer level plus loading, protocol-error, overflow, and reserved bits.
- RLC IMU/RLC mailbox groups define data payload registers, command/control words, busy/error/done/toggle status bits, and two-bit mutex fields.
- `GFX_IMU_C2PMSG_0` through `GFX_IMU_C2PMSG_47` are homogeneous 32-bit data registers. `GFX_IMU_C2PMSG_ACCESS_CTRL0` and `GFX_IMU_C2PMSG_ACCESS_CTRL1` define compact three-bit access fields covering individual or grouped C2P message registers.
- The generated comments introduce address-block boundaries, but this file does not define register offsets. Offsets for these names live in the matching `gc_12_1_0_offset.h` header.

## Control Flow

There is no executable control flow, branching, function call, or inline helper in this chunk. The constants shape control flow indirectly through callers that read, write, poll, or update GC MMIO registers.

The typical consuming flow is:

1. A v12.1 amdgpu or KFD source file includes `gc/gc_12_1_0_offset.h` and this `gc/gc_12_1_0_sh_mask.h`.
2. Code computes a register address using offset macros such as `regRLC_RLCS_BOOTLOAD_STATUS` or `regRLC_SPM_MC_CNTL`.
3. Code uses `REG_GET_FIELD`, `REG_SET_FIELD`, direct masks, and shifts from this header to test or compose field values.
4. The computed values are passed to MMIO helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_NO_KIQ`, or related SOC15 helpers.

Visible examples in nearby v12.1 code include `gfx_v12_1.c` polling `RLC_RLCS_BOOTLOAD_STATUS__BOOTLOAD_COMPLETE`, programming `RLC_SPM_MC_CNTL__RLC_SPM_VMID`, and checking `RLC_RLCS_FED_STATUS` SDMA FED error fields. `imu_v12_1.c` includes this generated header for GC 12.1.0 IMU support, although the visible early load path mostly writes IMU RAM offset registers not covered by this chunk.

## State And Data Effects

- The chunk itself has no mutable state and performs no hardware access.
- Consumer-visible state represented here includes interrupt-handler FIFO levels/errors, RLC core run/reset/status bits, firmware and bootload status, interrupt vectors, doorbell configuration and status, safe-mode handshakes, SMU/SRM/GPM command mailboxes, SPM programming state, GRBM idle/busy state, page-gating state, SDMA/IH/FED error and interrupt state, security/firewall violation status, clock-gating overrides, and GFX IMU mailbox/scratch/SOC request state.
- Several fields are handshake-oriented rather than plain configuration: safe-mode `CMD`/`MESSAGE`/`CMD_STATUS`, bootload `BOOTLOAD_COMPLETE`/error bits, IMU/RLC busy/error/message-done/toggle bits, mutex fields, SOC request busy/error bits, and interrupt force/clear vectors.
- Packed status registers require exact masks. A wrong field width can misreport a neighboring bit as an error, busy state, power state, interrupt, or reserved value.
- Full-width message, command, scratch, and data macros intentionally expose all 32 bits; their semantics are determined by firmware protocols or adjacent driver code, not by this header.

## Dependencies

- Matching offsets come from `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_offset.h`; this chunk provides field layout only.
- Direct include consumers of this GC 12.1.0 mask header include `amdgpu/gfx_v12_1.c`, `amdgpu/imu_v12_1.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/mes_v12_1.c`, `amdgpu/soc_v1_0.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/amdgpu_amdkfd_gfx_v12_1.c`, and KFD v12.1 queue/MQD management code.
- Register access depends on AMDGPU/SOC15 helper macros such as `SOC15_REG_OFFSET`, `GET_INST`, `RREG32_SOC15`, `WREG32_SOC15`, `REG_GET_FIELD`, and `REG_SET_FIELD`.
- Firmware and microcontroller protocols are external dependencies for many command/message fields: RLC firmware, IMU firmware, SMU/PSP interfaces, and CP/MES/MEC debug access paths interpret the 32-bit payload values.
- Address-block comments indicate generated ASIC database structure, but the generator and source register database are not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the central invariant. A one-bit shift or mask error can cause a driver to poll the wrong completion bit, clear the wrong interrupt, mis-detect a FED/SDMA error, or program an adjacent hardware control bit.
- Macro names are API. AMDGPU code commonly builds field names through token-pasting macros, so renaming or changing suffix conventions can break compilation even if values are unchanged.
- Reserved fields are still represented by masks. Consumers should not infer writability from the presence of a reserved mask; write paths should preserve reserved bits unless hardware documentation says otherwise.
- Several groups are repeated and visually regular, such as SDMA lanes, C2P message registers, general registers, GCR data, scratch registers, and interrupt vectors. Copy/paste or generation drift in one member may compile cleanly while corrupting a single hardware lane.
- This chunk includes security/firewall and PSP debug-related fields. Misprogramming access-level, CAM, IOV, or firewall status fields can have security, virtualization, or isolation consequences beyond a local graphics fault.
- Handshake fields are timing-sensitive in consumers. For example, busy/error/done/toggle and safe-mode status bits must be interpreted according to the owning firmware or microcontroller protocol, not just as independent booleans.
- The line range is not a standalone syntactic unit: it starts after the register comment for `RLC_GFX_IH_CLIENT_SE_STAT_H` and ends before the rest of the `GFX_IMU_SCRATCH_*` sequence.

## Unresolved Cross-Chunk References

- Lines before 20305 contain the start of `RLC_GFX_IH_CLIENT_SE_STAT_H`, including the SE4-SE7 shift definitions and earlier mask fields. This chunk only sees the final SE7 mask tail.
- Lines after 22811 continue `GFX_IMU_SCRATCH_9` and likely the remaining GFX IMU scratch/message or later register groups; this chunk cannot verify the full scratch sequence or file closing guard.
- The corresponding `reg*`/`mm*` offset macros are outside this file chunk in `gc_12_1_0_offset.h`, so absolute MMIO addresses and base indexes cannot be resolved here.
- Runtime meaning for command/message payloads is split across driver code and firmware interfaces. The field names expose transport and status bits, but not command enumerations or mailbox payload schemas.
- Generated register-map correctness cannot be proven from this chunk alone; it depends on the external ASIC register database and consistency with adjacent generated GC 12.1.0 headers.
