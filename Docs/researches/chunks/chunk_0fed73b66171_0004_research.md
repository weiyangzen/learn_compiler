# Chunk Research: chunk_0fed73b66171_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_sh_mask.h`
Line range: 14962-15682

## Scope

This chunk is the final slice of the generated AMD GMC 8.1 register field mask/shift header. It contains C preprocessor constants only: `#define` values for bit masks and bit shifts used to pack, unpack, or update fields in memory-controller, arbitration, and MCIF writeback registers. It ends with the closing `#endif /* GMC_8_1_SH_MASK_H */`, so this range closes the full header.

The chunk starts in the middle of the `MC_SEQ_DLL_STBY` register definition. The matching mask for `MC_SEQ_DLL_STBY__MSTRSTBY_VAL` is on line 14961, immediately before the requested range; line 14962 contains only that field's `__SHIFT`. Within the requested range there are 719 `#define` directives: 359 visible `*_MASK` definitions and 360 visible `__SHIFT` definitions. The one extra shift is caused by the range boundary.

## APIs And Data Defined

- The public API surface is a large set of generated macros named `<REGISTER>__<FIELD>_MASK` and `<REGISTER>__<FIELD>__SHIFT`.
- Mask macros define the bit lane occupied by a hardware field in a 32-bit MMIO register value.
- Shift macros define the least-significant bit position for that same field.
- These are field-definition constants, not register offsets. The matching `gmc_8_1_d.h` offset header and register-access helpers are needed before software can read or write the actual hardware locations.

Major register families visible in this range:

- `MC_SEQ_DLL_STBY` and `MC_SEQ_DLL_STBY_LP`: DLL standby and low-power standby controls, including enable, forced VCTRLADC/master-standby values, entry/standby/exit delays, and TCKE extension fields.
- `MC_DLB_*`: memory-controller DLB/data-loopback style configuration, PRBS run/error controls, sweep/FIFO reset controls, write masks, sticky error/lock/sweep status, and eight miscellaneous 32-bit status data registers.
- `MC_ARB_HARSH_*`: read/write arbitration controls for harsh scheduling. These include priority-enable masks, high/low threshold groups, bandwidth-period groups, bandwidth-count groups, saturation groups, and read/write control bits such as force-highest, round-robin mode, bank-age-only, legacy mode, catchup, stall forcing, and performance-monitor selection.
- `MC_ARB_GRUB_PRIORITY*`: read and write GRUB priority fields for clients such as CB, DB, TC, ACPG, ACPO, DMIF, MCIF, RLC, VMC, SDMA, SMU, VCE, UVD, XDMA/XDMAM, HDP, UMC, SEM, IH, VP8, ISP, VIN0, and reserved slots.
- `MCIF_WB_*`: MCIF writeback buffer manager controls, status, pitch, per-buffer status for buffers 1-4, arbitration and urgency-watermark controls, test-debug index/data, luma/chroma buffer addresses and offsets, VCE-side buffer-manager controls, and HV/default/allowed VMID controls.

## Control Flow

There is no runtime control flow in this chunk. It is data-only preprocessor content.

The typical consuming flow is indirect:

1. A GMC 8.1, DCE, power-management, SDMA, UVD, or KFD implementation includes `gmc_8_1_sh_mask.h` together with `gmc_8_1_d.h`.
2. Code reads a register through MMIO helpers or prepares a write value.
3. Field helper macros use the `*_MASK` and `__SHIFT` constants to isolate, clear, encode, or decode a field.
4. The resulting value is written back to the register or interpreted as hardware status.

Because this is a mask header, it influences control flow only through later register access decisions. For example, status masks can decide whether a buffer is active or locked, and control masks can decide which writeback, arbitration, loopback, or standby fields are modified.

## State And Data Effects

- The chunk itself has no mutable program state and performs no reads or writes.
- Its constants are compile-time data used by C expressions that manipulate 32-bit register values.
- Hardware state affected by consumers includes memory-controller standby timing, data-loopback and PRBS test state, FIFO/reset/sweep state, memory arbitration priorities and throttling, MCIF writeback buffer ownership/status/addressing, writeback interrupts, line counters, overflow/error flags, and VMID permission/default state.
- Most fields appear as mask/shift pairs. Full-register fields use `0xffffffff` masks with shift `0`, for example several `DATA`, address, and PRBS error-limit fields.
- Per-buffer MCIF writeback status fields repeat for buffers 1-4 with identical bit layout: active, SW/VCE locked, overflow, disable, mode, buffer tag, next buffer, field, current line, long/short line errors, frame-length error, plus secondary current-line/new-content/color-depth status.

## Dependencies

- The matching register-offset header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gmc/gmc_8_1_d.h`; this chunk only defines field positions.
- Known direct includers of `gmc_8_1_sh_mask.h` include `amdgpu/gmc_v8_0.c`, `amdgpu/dce_v10_0.c`, `amdgpu/sdma_v3_0.c`, `amdgpu/amdgpu_amdkfd_gfx_v8.c`, `amdgpu/vi.c`, display compressor code, and several PowerPlay BACO/SMU managers.
- MCIF writeback field names are mirrored in other ASIC-generation headers and are consumed by display writeback infrastructure through register/field table macros in files such as `display/dc/dcn10/dcn10_dwb.h`, although newer DCN headers often use instance-prefixed variants.
- Register access depends on AMDGPU/DC MMIO helpers and token-pasting field macros that expect the exact generated names and suffix conventions.
- Hardware semantics are external to this generated file. The source database or register specification that produced these masks is not present in this chunk.

## Risks And Invariants

- Numeric fidelity is the main invariant. A changed mask or shift can silently encode a field into the wrong bits while preserving compilation.
- The chunk starts mid-pair: `MC_SEQ_DLL_STBY__MSTRSTBY_VAL__SHIFT` lacks its matching mask inside the requested range because `MC_SEQ_DLL_STBY__MSTRSTBY_VAL_MASK` is on line 14961.
- Mask/shift pairs must remain consistent. For a contiguous field, the shift should match the low bit of the mask; generated validators should account for full-register masks, reserved/client-specific fields, and the boundary exception above.
- Names are part of the API. Token-pasting users depend on exact register names, field names, `_MASK`, and `__SHIFT` suffixes.
- Several groups are highly repetitive across read/write halves, buffers, and client groups. Copying a field from the wrong half or instance can compile but update an unrelated client, buffer, or arbitration lane.
- MCIF writeback address fields are full 32-bit addresses, while offset fields are narrower `0x3ffff` values. Treating offsets as full addresses, or vice versa, would corrupt writeback programming.
- Interrupt acknowledge and enable fields share nearby bits in the buffer-manager control registers. Consumers must distinguish status, enable, and ack semantics rather than treating similarly named fields as interchangeable.
- `MCIF_WB_HVVMID_CONTROL__MCIF_WB_ALLOWED_VMID_MASK_MASK` has a doubled `MASK` token in the generated macro name. This appears intentional from the field name `MCIF_WB_ALLOWED_VMID_MASK`; cleanup scripts must not collapse it to a different symbol.

## Unresolved Cross-Chunk References

- The opening license, include guard, and most earlier GMC 8.1 field definitions are outside this chunk.
- The missing `MC_SEQ_DLL_STBY__MSTRSTBY_VAL_MASK` partner for the first line is in the previous chunk at line 14961.
- Register offsets and base addresses for all visible fields require `gmc_8_1_d.h` and the calling driver's register access macros.
- Runtime behavior is implemented outside this header in AMDGPU GMC/DCE/SDMA/UVD/KFD and PowerPlay code; this chunk only supplies field constants.
- The authoritative generator input or hardware register database is not visible here, so the reason for exact field widths, reserved positions, and client ordering remains external.
