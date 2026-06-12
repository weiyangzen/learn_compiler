# Chunk Research: chunk_8f11497cfd26_0010

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_12_1_0_sh_mask.h`
Line range: 22812-25190

## Scope

This chunk is part of a generated AMD GC 12.1.0 register field mask header. It contains C preprocessor constants only; there are no functions, structs, inline helpers, branches, or runtime side effects in this line range.

The public API surface is the macro naming convention:

- `REGISTER__FIELD__SHIFT`: bit offset for a field.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

These macros are intended to be paired with register-address macros from the matching offset header and consumed by AMDGPU/KFD code that reads, writes, packs, or tests MMIO register fields.

## Major Register Groups

### GFX IMU and RLC interface, lines 22812-23511

This section continues the `GFX_IMU_*` register block. It starts mid-definition with `GFX_IMU_SCRATCH_9__DATA_MASK`; the corresponding `GFX_IMU_SCRATCH_9__DATA__SHIFT` is before the chunk.

Covered IMU state and control fields include:

- Scratch registers `GFX_IMU_SCRATCH_10` through `GFX_IMU_SCRATCH_15`, each exposing a full-width `DATA` field.
- Firmware/global timestamp registers: `GFX_IMU_FW_GTS_LO/HI`, `GFX_IMU_GTS_OFFSET_LO/HI`, and `GFX_IMU_RLC_GTS_OFFSET_LO/HI`.
- Interrupt controller fields: `GFX_IMU_CORE_INT_STATUS`, `GFX_IMU_PIC_INT_MASK`, `GFX_IMU_PIC_INT_LVL`, `GFX_IMU_PIC_INT_EDGE`, `GFX_IMU_PIC_INT_PRI_0` through `_7`, `GFX_IMU_PIC_INT_STATUS`, `GFX_IMU_PIC_INTR`, and `GFX_IMU_PIC_INTR_ID`.
- Interrupt-handler metadata: `GFX_IMU_IH_CTRL_1/2/3` and `GFX_IMU_IH_STATUS`, including context, ring, VM, VF, and source ID fields.
- Clocking, doorbell, RLC, DPM, and fence controls: `GFX_IMU_CLK_CTRL`, `GFX_IMU_DOORBELL_CONTROL`, `GFX_IMU_RLC_CG_CTRL`, `GFX_IMU_RLC_THROTTLE_GFX`, `GFX_IMU_RLC_RESET_VECTOR`, `GFX_IMU_RLC_OVERRIDE`, `GFX_IMU_DPM_CONTROL`, `GFX_IMU_FENCE_CTRL`, and related counters/logging registers.
- IMU core debug/control state: `GFX_IMU_PROGRAM_CTR`, `GFX_IMU_CORE_CTRL`, and `GFX_IMU_CORE_STATUS`.
- Power/reset/isolation controls: `GFX_IMU_PWROKRAW`, `GFX_IMU_PWROK`, `GFX_IMU_GAP_PWROK`, `GFX_IMU_RESETn`, `GFX_IMU_GFX_RESET_CTRL`, `GFX_IMU_VDCI_RESET_CTRL`, and `GFX_IMU_GFX_ISO_CTRL`.
- Timer registers for timer 0 and timer 1, including control, compare auto-increment, interrupt enable, compare values, and current value.
- IMU memory access windows: `GFX_IMU_D_RAM_ADDR/DATA`, `GFX_IMU_I_RAM_ADDR/DATA`, `GFX_IMU_RLC_RAM_INDEX`, `GFX_IMU_RLC_RAM_ADDR_HIGH/LOW`, and `GFX_IMU_RLC_RAM_DATA`.
- The `CHIP_XCD_gfxip_xcc_gfx_cpwd_gfx_imu_cpwd_gfx_imu_pspdec` address block starts at line 23494 and defines RLC bootloader address/size plus IMU instruction RAM fields.

`GFX_IMU_FUSESTRAP` appears as a comment without visible field macros in this chunk.

### GRBMH block, lines 23512-23807

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_grbmhdec` address block defines GRBMH control, status, clock-gating, reset, error, and sync fields:

- `GRBMH_CNTL` exposes read timeout and last-read-error reporting.
- `GRBMH_INTF_CNTL` can disable RSMUSE and GRBM paths.
- `GRBMH_STATUS` maps clean/busy state for major graphics units such as SC, DB, CB, UTCL1, TCP, GL1/GL2, GE, RLC, WGS, PA, TA, SX, and SPI.
- `GRBMH_FGCG0_TARG`, `GRBMH_FGCG1_TARGVF`, and `GRBMH_FGCG2_MISC` provide many fine-grain clock-gating target bits.
- `GRBMH_SOFT_RESET` exposes soft reset bits for graphics sub-blocks.
- `GRBMH_READ_ERROR` and `GRBMH_INVALID_PIPE` describe captured fault address/requester/pipe metadata.
- `GRBMH_SYNC` exposes perfmon and graphics sync bits.

### GE and PA block, lines 23808-23971

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_padec` address block covers geometry and primitive assembly/scan-converter controls:

- `GE_RATE_CNTL_1` and `GE_RATE_CNTL_2` define per-stage rate-control timing/mode fields for LS/HS/ES/GS and merged shader modes.
- `CC_GC_SHADER_ARRAY_CONFIG` exposes inactive WGP bits.
- `GE_SE_CNTL_STATUS`, `GE_SPI_IF_SAFE_REG`, and `GE_PA_IF_SAFE_REG` provide busy/status and safe-register interface fields.
- `PA_CL_ENHANCE` is a dense configuration register for clipping, NGG, debug selection, rate control, clock overrides, and spare bits.
- `PA_CL_RESET_DEBUG`, `PA_PH_DEBUG_CNTL`, and `PA_SC_DEBUG_CNTL` expose debug, clear, event history, and event filter fields.
- `PA_SU_CNTL_STATUS`, `PA_CL_CNTL_STATUS`, and `PA_SC_FIFO_DEPTH_CNTL` expose busy/FIFO status or control fields.

### SQ and SQC block, lines 23972-24626

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_sqdec` address block defines shader queue and shader cache configuration:

- `SQ_CONFIG` controls shader queue behavior such as SGPR persistence/kill, replay sleep count, illegal instruction/export/clause detection, issue behavior, and prefetch limiting.
- `SQC_CONFIG` describes instruction/data cache sizing, miss/hit FIFO sizing, invalidation behavior, bank forcing, clock disables, and GCR-related controls.
- `SQ_RANDOM_WAVE_PRI`, `SQ_FIFO_SIZES`, `SQ_ARB_CONFIG`, `SQ_DYN_VGPR`, and `SQ_PIT_WEIGHT` configure scheduling, queues, arbitration, VGPR behavior, and PIT weights.
- `SQ_DSM_CNTL` and `SQ_DSM_CNTL2` expose DSM stall/backpressure and error-injection controls.
- `SQG_*` status/config/UTCL0 fields cover SQ global status, GL1X controls, performance snapshot control, interrupt auto-mask/message control, VMID fault/error clear, PIT, retry thresholds, and work-slot status.
- `SQ_WATCH0` through `SQ_WATCH3` expose address/control watchpoint fields.
- `SQ_IND_INDEX`, `SQ_IND_DATA`, and `SQ_CMD` define indirect access and command fields.
- `SQC_WSM_CONTROL`, `SQC_PIT_CONTROL0/1/2`, `SQC_UTCL0_*`, `SQC_MISC_CONFIG`, and timeout registers cover work-slot management, throttling/PIT, UTCL0 fault/retry/control, clock gating, timeout configuration, and SIMD timeout status.

### SX debug block, lines 24627-25190

The `CHIP_XCD_gfxip_xcc_gfx_se_gfx_se_shsdec` address block begins at line 24627 and defines SX debug/busy observation registers:

- `SX_DEBUG_BUSY` through `SX_DEBUG_BUSY_7` mostly expose one-bit valid/busy/free/scoreboard/request/blend/data-path state for color paths, requesters, DB interfaces, buffers, and blend queues.
- `SX_DEBUG_1` exposes local SX controls including color bypass, debug index, and power/performance related fields.
- `SX_DEBUG_BUSY_8` maps position-bank busy bits for banks 0 through 7 and values 0 through 3.
- `SX_DEBUG_BUSY_9` starts at line 25147 and maps index-bank busy bits. This register is incomplete in this chunk; only all shift definitions and the first eleven mask definitions through `IDX_BANK5VAL1_BUSY_MASK` are visible by line 25190.

## Control Flow and State

There is no C control flow in this chunk. The effective control flow is external: driver code includes this header and uses the constants to update hardware registers through MMIO helpers.

The represented state is hardware state, not in-memory software state. Fields can be grouped by likely usage:

- Control/configuration state: clock gating, reset, isolation, doorbell, RLC boot/RAM, DPM, timers, SQ/SQC cache and scheduler controls, PA/GE rate/debug controls.
- Status/observation state: busy, clean, interrupt status, IH busy, error/fault indicators, timeout status, SX debug busy signals.
- Address/data windows: IMU RLC RAM, IMU instruction/data RAM, indirect SQ access, watchpoint address registers.
- Interrupt state: PIC masks, levels, edges, priorities, pending status, interrupt ID, and IH metadata.

## Dependencies

- This header depends on the C preprocessor and the outer include guard defined at the top of `gc_12_1_0_sh_mask.h`, outside this chunk.
- It is normally paired with `gc_12_1_0_offset.h`, which supplies register addresses while this file supplies shifts and masks.
- Visible generated address-block comments tie these macros to GC 12.1.0 hardware blocks: IMU CPWD/PSP decode, GRBMH, PA decode, SQ decode, and SH/SX decode.
- Repository consumers found outside this chunk include AMDGPU/KFD source files such as `amdgpu/imu_v12_1.c`, `amdgpu/gfx_v12_1.c`, `amdgpu/gfxhub_v12_1.c`, `amdgpu/sdma_v7_1.c`, `amdgpu/mes_v12_1.c`, and KFD queue/MQD management for v12.1.
- Some values correspond to semantic enum spaces in `sources/linux/drivers/gpu/drm/amd/include/soc24_enum.h`, especially performance/debug selectors and SX-related enums, but this chunk itself only defines raw bit positions and masks.

## Risks

- This is generated hardware contract data. Manual edits can silently corrupt register programming even if the C code still compiles.
- Several masks occupy bit 31 and use the `L` suffix, for example `0x80000000L`. Consumers should keep using unsigned register-sized types and existing kernel bitfield idioms to avoid signedness surprises.
- Many fields are reserved, unused, spare, debug, reset, clock-gating, or error-injection controls. Writing them without hardware sequencing can hang, reset, isolate, or misconfigure graphics blocks.
- Status and control fields share the same macro style. Call sites must know register access semantics from hardware documentation or surrounding driver logic; the macros do not encode read-only, write-one-to-clear, sticky, or reset-default behavior.
- The chunk boundaries split register definitions. Tools that process only this chunk must not assume `GFX_IMU_SCRATCH_9` or `SX_DEBUG_BUSY_9` are complete.

## Unresolved Cross-Chunk References

- `GFX_IMU_SCRATCH_9__DATA__SHIFT` and the `//GFX_IMU_SCRATCH_9` comment are immediately before line 22812.
- `SX_DEBUG_BUSY_9` continues after line 25190 with the remaining mask definitions, and later chunks likely contain `SX_DEBUG_BUSY_10` and following SX debug registers.
- The outer file guard, copyright, and earlier address blocks are outside this chunk.
- Register address definitions are outside this file in the matching GC 12.1.0 offset header.
- Runtime interpretation depends on driver call sites and hardware documentation outside this generated mask header.
