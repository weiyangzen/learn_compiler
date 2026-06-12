# Chunk Research: chunk_0057a004c370_0017

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_sh_mask.h`
Line range: 39993-42421

## Scope

This chunk is a generated-style slice of the GC 11.0.3 shift/mask header. It contains only C preprocessor constants for hardware register bitfields: no functions, structs, enums, storage objects, conditionals, or executable statements appear in the requested range.

The visible range spans the tail of the `RLC_RLCS` register block, complete subranges for `gc_pfvfdec_rlc`, `gc_pwrdec`, and `gc_pspdec`, and the start of the `gc_gfx_imu_gfx_imudec` block. It defines 2,172 macros: 1,085 `__SHIFT` constants and 1,087 `_MASK` constants. The two-count difference is a boundary effect because the chunk begins with `_MASK` definitions for `RLC_RLCS_GCR_DATA_2`, whose matching `__SHIFT` definitions are in the preceding chunk.

## APIs And Data Defined

The exported API surface is the token-pasting macro convention used by AMDGPU register helpers:

- `REGISTER__FIELD__SHIFT` gives the starting bit position for a field.
- `REGISTER__FIELD_MASK` gives the 32-bit field mask, usually with an `L` suffix.
- Consumers combine these with matching offset macros from `gc_11_0_3_offset.h`, commonly through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, and `WREG32_SOC15`.

Major visible register families:

- `RLC_RLCS` control/status and messaging fields: GCR data/status, perfmon clock state, UTCL2 override behavior, IMU-to-RLC and RLC-to-IMU message data/control/toggle registers, telemetry, mutex, status, IMU RAM access, doorbell fence, SDMA interrupt state, PMM CGCG state, graphics memory power-control data, graphics RM validity, and RLC interrupt handler control/status.
- `gc_pfvfdec_rlc` fields: `RLC_SAFE_MODE`, SPM sample and MC controls, SPM interrupt controls/status/info, CSIB address/length, CP scheduler and EOF interrupt fields, and several spare interrupt registers.
- `gc_pwrdec` clock/power fields: TCC disable, SPI debug clock control, many `CGTT_*_CLK_CTRL` blocks for VGT/IA/WD/GS_NGG/PA/SC/SQ/CP/CPF/CPC/RLC/PH and related blocks, SQ ALU/TEX/LDS clocks, TA/DB/CB clock gating, GL1/GL2/GCEA/GL1C/CHA/GUS/CHC/CHCG internal clock-gating controls, and MGCG override fields.
- `gc_pspdec` fields: MES/MEC/GFX RS64 debug-memory index address/data registers, CPG/CPC PSP debug override bits, GRBM IOV error FIFO metadata, GRBM secure/CAM index/data registers, and the RLC firmware violation address.
- `gc_gfx_imu_gfx_imudec` fields: `GFX_IMU_C2PMSG_0` through `_47`, message flags, C2PMSG access control, power-management IRQ request, MP1/RLC mutexes, IMU/RLC message data and command registers, RLC/IMU status, SOC indirect access request/data/address, VF control, telemetry, scratch registers, timestamp/offset registers, IMU interrupt controller mask/level/edge/priority/status fields, interrupt handler controls, fuse strap, VID change control, clock/bypass/doorbell controls, RLC reset/override/throttle controls, DPM counters, and the start of RLC RAM addressing.

The chunk contains several full-width data fields, including message, scratch, RAM data, command, and context-id registers. It also contains repeated 32-bit one-bit field layouts for IMU interrupt mask, level, edge, and status registers, plus packed 8-bit priority fields in `GFX_IMU_PIC_INT_PRI_0` through `_7`.

## Control Flow

There is no local runtime control flow. The file contributes compile-time constants consumed by C code that performs MMIO reads, writes, and read-modify-write operations.

Typical consuming flow:

1. A GC 11.0.3 source file includes both `gc_11_0_3_offset.h` and `gc_11_0_3_sh_mask.h`.
2. Code names a register and field through a helper such as `REG_SET_FIELD(value, REGISTER, FIELD, new_value)`.
3. The helper token-pastes `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT` from this header to isolate, insert, or extract the bitfield.
4. The resulting value is written to the register offset supplied by the matching offset header and SOC15 base table.

This chunk can therefore affect control decisions indirectly. Status fields such as `GCR_BUSY`, SDMA interrupt pending bits, RLC/IMU message toggles, IMU FIFO overflow/underflow, SOC request error, interrupt status bits, IH busy, and DPM busy masks may be used by polling loops or error handling outside the header.

## State And Data Effects

The chunk itself has no mutable state and performs no I/O. Its constants describe hardware state layout for consumers.

Hardware state indirectly affected by consumers includes RLC safe mode, SPM sampling and interrupts, RLC/IMU mailbox traffic, IMU RAM programming, SDMA interrupt acknowledgement, clock gating and power-gating overrides across major graphics blocks, PSP debug access behavior, GRBM virtualization/security CAM state, IMU C2P mailbox permissions, IMU telemetry and scratch state, interrupt-controller routing/masking/priority, GFX clock bypass/divider controls, doorbell fence behavior, RLC reset vector selection, and DPM accumulation counters.

One local consumer anchor is `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, which includes this header and writes `regGFX_IMU_RLC_RAM_ADDR_HIGH`, `regGFX_IMU_RLC_RAM_ADDR_LOW`, and `regGFX_IMU_RLC_RAM_DATA` while programming IMU RLC RAM golden values. This chunk contains the high-address field definition and the next chunk continues the low-address/data fields.

## Dependencies

- The matching offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_0_3_offset.h`; it provides `reg...` offsets for the field layouts defined here.
- Local GC 11.0.3 consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/imu_v11_0_3.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v11_0_3.c`, and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v3_0_3.c`.
- Register helper macros such as `REG_SET_FIELD`, `REG_GET_FIELD`, `RREG32_SOC15`, `WREG32_SOC15`, and `WREG32_SOC15_OFFSET` supply the token-pasting and MMIO access behavior. This header only supplies field positions and masks.
- SOC15 register base data in `adev->reg_offset[...]` and related GC IP base tables supplies absolute register base addresses.
- Firmware and hardware contracts are external dependencies. IMU, RLC, PSP, MES/MEC, SDMA, GRBM, clock-gating, and interrupt-controller behavior cannot be fully derived from this generated header alone.

## Risks And Invariants

- Exact macro names are API. A rename, missing underscore, changed suffix, or changed field name can break token-pasting consumers even if the numeric value is still correct.
- Shift and mask values must remain synchronized. A correct mask with an incorrect shift will silently encode or decode the wrong field.
- Reserved/TBD fields are still part of the generated layout. Consumers should not infer safe write values from names such as `RESERVED`, `TBD*`, or `BUSY_MASK`; hardware documentation or existing driver sequencing is still required.
- Many fields are control overrides for clock gating, power gating, safe mode, RLC reset, PSP debug behavior, and doorbell fencing. Incorrect masks can cause hangs, lost interrupts, bad power-state transitions, or writes to security/virtualization controls.
- Repeated IMU interrupt definitions are regular but easy to corrupt mechanically: 32 one-bit mask/level/edge/status fields, eight priority registers with four 8-bit fields each, and compact IH routing fields.
- Some field names intentionally repeat concepts with different prefixes, such as `RLC_RLCS_IMU_RLC_STATUS`, `RLC_RLCS_RLC_IMU_STATUS`, `GFX_IMU_RLC_MSG_STATUS`, and `GFX_IMU_RLC_STATUS`. They are not interchangeable.
- Boundary-local completeness checks must account for adjacent chunks. This chunk starts with masks whose shifts are before line 39993 and ends in the middle of a broader RLC RAM register sequence.

## Unresolved Cross-Chunk References

- Lines before 39993 contain the beginning of the `RLC_RLCS_GCR_DATA_*` sequence, including `RLC_RLCS_GCR_DATA_2__PHASE_4__SHIFT` and `RLC_RLCS_GCR_DATA_2__PHASE_5__SHIFT`.
- Lines after 42421 continue the GFX IMU RLC RAM group with `GFX_IMU_RLC_RAM_ADDR_LOW`, `GFX_IMU_RLC_RAM_DATA`, fence controls, fence logs, and later GC 11.0.3 field definitions.
- The file-level include guard, license header, earlier GC register families, later GC register families, and final `#endif` are outside this range.
- The matching `gc_11_0_3_offset.h` must be consulted to map these field layouts to register offsets; this chunk alone cannot identify addresses.
- Actual register sequencing, polling timeouts, lock ordering, firmware protocols, and write restrictions live in AMDGPU implementation files and hardware documentation, not in this macro-only slice.
