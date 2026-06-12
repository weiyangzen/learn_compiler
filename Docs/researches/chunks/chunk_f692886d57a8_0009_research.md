# Chunk Research: chunk_f692886d57a8_0009

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_1_4_sh_mask.h`
Line range: 19546-22080

## Scope

This chunk is a contiguous slice of the generated DCN 3.1.4 register shift/mask header for AMD display hardware. It contains preprocessor constants only: 2,110 visible `#define` lines, split into 1,056 `__SHIFT` definitions and 1,054 `_MASK` definitions. There are no C functions, structs, enums, branches, or storage declarations in the requested range.

The line range starts at the final mask field for `HUBPREQ2_DCN_DMDATA_VM_CNTL` and then covers the rest of several DCN display register blocks:

- Late `HUBPREQ2` VM, prefetch, flip, nominal, delivery, cursor-settings, and memory-power fields.
- Complete `HUBPRET2`, `CURSOR0_2`, and `DC_PERFMON8` field definitions.
- Complete `HUBP3`, `HUBPREQ3`, `HUBPRET3`, `CURSOR0_3`, and `DC_PERFMON9` field definitions.
- DPP instance 0 blocks for `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and the beginning-to-middle of `CM0`.
- `CM0_CM_GAMCOR_RAMA` region fields and most of `CM0_CM_GAMCOR_RAMB` region fields through the first mask of `CM0_CM_GAMCOR_RAMB_REGION_26_27`.

## APIs And Data Contract

This header exposes generated macro names following the AMD display register convention:

```c
#define <REGISTER>__<FIELD>__SHIFT <bit-position>
#define <REGISTER>__<FIELD>_MASK   <bit-mask>L
```

The macros are consumed indirectly by register-helper macros such as `FD_SHIFT`, `FD_MASK`, `REG_FIELD`, `SR`, `HUBP_SF`, `TF_SF`, `IPP_SF`, `DMUB_SF`, and irq-service register tables. The paired shift and mask constants form the field contract for read-modify-write operations and packed field extraction. The paired definitions must agree: a field shifted by `__SHIFT` must land inside the corresponding `_MASK`.

Visible API groups include:

- `HUBP3_*`: surface format, tiling, viewport, request-size, blanking, soft reset, clock-gating, VM page, debug, and performance measurement fields for hub pipe instance 3.
- `HUBPREQ2_*` and `HUBPREQ3_*`: request-side surface pitch, address, meta-address, flip-control, VM aperture/TLB, DMDATA VM, TTU QoS, prefetch, blanking, flip, nominal, line-delivery, cursor, and memory-power fields.
- `HUBPRET2_*` and `HUBPRET3_*`: return-side DET buffer control, pack/crossbar fields, memory-power control/status, read-line reporting, and interrupt fields.
- `CURSOR0_2_*` and `CURSOR0_3_*`: cursor enable/mode/format, expansion mode, address, size, position, hot spot, stereo, destination offset, memory-power, DMDATA address/control/QoS/status, and software data fields.
- `DC_PERFMON8_*` and `DC_PERFMON9_*`: perf counter source, clear/send/overflow controls, state, global perfmon mode, window controls, and counter value fields.
- `DPP_TOP0_*`: DPP clock/reset, CRC value/control, and host-read rate fields.
- `CNVC_CFG0_*` and `CNVC_CUR0_*`: input pixel format, conversion controls, float conversion bias/scale, color key ranges, alpha LUT, pre-dealpha/pre-realpha, pre-CSC matrices for normal and B paths, and cursor conversion controls.
- `DSCL0_*`: scaler coefficient RAM, scaler mode/taps/init/ratios, manual replication, DSCL control/update/autocal, overscan, OTG blanking, recout/MPC sizing, line-buffer format, memory-power, OBUF control, and OBUF memory-power fields.
- `CM0_*`: color-management bypass/update, post-CSC and gamut-remap matrices for normal and B paths, bias, gamma-correction control/LUT access, and gamma-correction region metadata for RAM A and RAM B.

## Control Flow

There is no local runtime control flow. Build-time control flow is pure macro substitution:

1. DCN314 source files include `dcn_3_1_4_offset.h` for register offsets and this file for field positions.
2. Register-list macros instantiate arrays or structs of offsets, masks, and shifts.
3. Runtime driver code calls register helper operations such as `REG_SET`, `REG_UPDATE`, `REG_GET`, `REG_READ`, and `REG_WRITE`.
4. Those helpers use the generated mask/shift values to pack or unpack fields in memory-mapped display controller registers.

The visible chunk therefore participates in hardware programming paths for plane fetch, VM/page-table behavior, flip interrupts, cursor state, performance counters, DPP color conversion/scaling, CRC, and gamma correction, but it does not itself choose those paths.

## State And Semantics

All state represented here is hardware register state, not C-owned memory. The macros describe bit layout for 32-bit MMIO registers. Semantic state includes:

- Plane fetch state: `HUBP3` and `HUBPREQ3` fields describe surface format, tiling, viewport windows, swath/PTE/meta request sizing, VM apertures, TLB mode, flip state, in-use addresses, prefetch timing, delivery timing, and underflow/timeout status.
- Cursor state: `CURSOR0_2` and `CURSOR0_3` fields describe cursor image format, position, stereo behavior, address, power state, and DMDATA behavior.
- Interrupt and status state: `HUBPREQ*`, `HUBPRET*`, `HUBP3`, and `DC_PERFMON*` fields include clear/status bits, flip interrupt controls, read-line status, overflow flags, and perf counter state.
- Clock and power state: `HUBP3_HUBP_CLK_CNTL`, `HUBPREQ*_HUBPREQ_MEM_PWR_*`, `HUBPRET*_HUBPRET_MEM_PWR_*`, `CURSOR0_*_CURSOR_MEM_PWR_*`, `DSCL0_DSCL_MEM_PWR_*`, and `DSCL0_OBUF_MEM_PWR_CTRL` describe clock enable/gating and SRAM/memory power controls.
- DPP pixel pipeline state: `DPP_TOP0`, `CNVC_CFG0`, `CNVC_CUR0`, `DSCL0`, and `CM0` fields describe format conversion, color-keying, alpha handling, pre/post CSC matrices, gamut remap, scaling coefficients, line-buffer format, CRC, and gamma-correction LUT/region controls.

Many fields are read-only status or current-mode mirrors by convention, such as `*_CURRENT`, `*_STATUS`, `*_STATE`, `*_INUSE`, `*_EARLIEST_INUSE`, `*_UPDATE_PENDING`, and `*_DONE`. Other fields are control bits or packed numeric parameters. The chunk does not encode access permissions, reset values, valid enum values, or sequencing constraints; those come from hardware specs and consuming driver code.

## Dependencies

Direct dependencies visible from the repository include:

- `dcn_3_1_4_offset.h`, which supplies the matching `reg*` offsets and base indices for the register names whose field masks are defined here.
- DCN314 consumers: `display/dc/resource/dcn314/dcn314_resource.c`, `display/dc/irq/dcn314/irq_service_dcn314.c`, and `display/dmub/src/dmub_dcn314.c` include this header.
- AMD display register helper layers such as `reg_helper.h` and `dmub_reg.h`, which expand field names into `FD_MASK(reg, field)` and `FD_SHIFT(reg, field)` references.
- Per-block register-field lists in hubp, cursor, dpp, ipp, perfmon, irq, and DMUB code. These lists rely on exact macro spelling and on synchronization between offset and sh/mask headers.
- Hardware-generated naming conventions shared with other DCN versions. Instance suffixes such as `2`, `3`, `8`, `9`, and `0` map these field definitions to repeated hardware blocks.

## Risks And Edge Cases

- The chunk begins in the middle of the `HUBPREQ2_DCN_DMDATA_VM_CNTL` definition group: the related `__SHIFT` lines and most masks are before line 19546. A chunk-local parser would see only `DMDATA_VM_DONE_MASK` for that register.
- The chunk ends in the middle of `CM0_CM_GAMCOR_RAMB_REGION_26_27`: only the four shifts and the first mask are visible. The remaining masks for region 26/27 are on following lines outside the requested range.
- This is generated register metadata. Manual edits are high risk because one wrong bit position can silently corrupt MMIO writes or reads while still compiling successfully.
- Mask/shift mismatches are not checked locally. A wrong `_MASK` can either clobber adjacent hardware fields during writes or return wrong values during reads.
- Register names must remain aligned with `dcn_3_1_4_offset.h`. A valid field macro without the matching register offset, or vice versa, breaks generated register tables at compile time.
- Fields with clear/status semantics, such as interrupt clear, underflow clear, timeout clear, overflow clear, and VM fault/underflow clear bits, are especially sensitive to incorrect masks because writes may acknowledge or lose hardware events.
- Power and clock-gating fields can affect hardware availability. Bad values in `*_MEM_PWR_*`, `*_CLOCK_ENABLE`, and gate-disable fields may cause hangs, blank output, or unreliable status reads.
- Color/scaler/gamma fields are dense packed numeric data. Off-by-one masks in matrix, coefficient, LUT, or region fields can produce subtle visual corruption rather than obvious failures.

## Unresolved Cross-Chunk References

- Lines before 19546 are needed to complete the `HUBPREQ2_DCN_DMDATA_VM_CNTL` field group that this chunk starts inside.
- Lines after 22080 are needed to complete `CM0_CM_GAMCOR_RAMB_REGION_26_27` and the rest of the CM0 gamma-correction RAMB region definitions.
- The corresponding offset declarations in `dcn_3_1_4_offset.h` are outside this chunk and are required to map these field definitions to actual MMIO addresses.
- The consuming register-field list macros are outside this chunk, so the exact subset of fields instantiated for each runtime object cannot be proven from this slice alone.
- Hardware access semantics, legal enum values, reset values, and sequencing rules are not represented in this sh/mask header and must be recovered from AMD display documentation or from higher-level DCN driver code.
