# Chunk Research: chunk_c9af22a0b261_0004

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_11_5_0_offset.h`
Line range: 7503-9971

## Scope

This chunk is part of AMD GC 11.5.0 generated register offset metadata. It exports preprocessor constants only: `reg*` MMIO register offsets, matching `*_BASE_IDX` constants for most direct MMIO registers, and `ix*` indexed-register offsets for indirect register spaces. There are no functions, structs, enums, inline routines, executable branches, or local storage declarations in this slice.

The chunk begins inside the prior `gc_perfddec` address block from line 7207, then covers multiple complete address blocks and ends inside the `sqind` address block. The source file itself is protected by `_gc_11_5_0_OFFSET_HEADER`, defined earlier in the file.

## APIs And Macro Surface

- Lines 7503-7740 finish the `gc_perfddec` performance-data register list. Visible families include `TCP`, `GL2C`, `GL2A`, `GL1C`, `CHC`, `CB`, `DB`, `RLC`, `RMI`, `GCR`, `PA_PH`, `UTCL1`, `GL1A`, `GL1H`, and `CHA` performance counter data registers. These are mainly `*_PERFCOUNTERn_LO` and `*_PERFCOUNTERn_HI` pairs plus a few filter/control registers such as `regTCP_PERFCOUNTER_FILTER`, `regTCP_PERFCOUNTER_FILTER2`, and `regTCP_PERFCOUNTER_FILTER_EN`.
- Lines 7743-8318 define `gc_perfsdec` at base address `0x36000`. This block contains performance selector/control registers for command processor subunits (`CPG`, `CPC`, `CPF`, `CP`), `GRBM`, geometry blocks (`GE1`, `GE2`), primitive/raster blocks (`PA_SU`, `PA_SC`, `SPI`, `PC`), shader blocks (`SQ`, `SQG`), thread-trace registers, `GCEA`, `SX`, `GDS`, `TA`, `TD`, cache/controller blocks, and more. All direct MMIO entries in this block have `_BASE_IDX 1`.
- Lines 8319-8346 define `gc_grtavfs_grtavfs_dec` at base address `0x3ac00`, exposing `regGRTAVFS_*` register-address/data/control/status macros and `regGFX_ICG_GRTAVFS_CTRL`.
- Lines 8347-8354 define a smaller `gc_grtavfsdec` view at the same base address `0x3ac00`, with `regRTAVFS_RTAVFS_REG_ADDR` and `regRTAVFS_RTAVFS_WR_DATA`.
- Lines 8355-8468 define `gc_cphypdec` at base address `0x3e000`. This is a command-processor hypervisor-facing register window with aliases such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR` sharing offset `0x5814`, along with ME/MEC microcode address/data/debug/bound registers. All visible base indexes are `1`.
- Lines 8469-8996 define `gc_rlcdec` at base address `0x3b000`. This large RLC block includes RLC control, status, safe-mode, firmware/ucode address-data windows, indirect/index/data accessors, SRAM/DRAM controls, save/restore state, SPM/performance monitor registers, clock/power controls, debug, IMU, and related command/status macros.
- Lines 8997-9002 define `gc_rlcsdec` at base address `0x3b980`, containing `regRLC_GPM_STAT`.
- Lines 9003-9044 define `gc_pfvfdec_rlc` at base address `0x2a600`, containing PF/VF-visible RLC safe mode, SPM interrupt/control, CSIB address/length, CP scheduler, EOF interrupt, and spare interrupt registers.
- Lines 9045-9178 define `gc_pwrdec` at base address `0x3c000`, covering clock-gating and power controls such as `regCGTS_TCC_DISABLE`, many `regGFX_ICG_*_CLK_CTRL` registers, `regCGTT_*` clock controls, and `regICG_*` controls.
- Lines 9179-9316 define `gc_hypdec` at base address `0x3e000`, covering hypervisor-side graphics priority, GRBM remap/state-register access, RLC/SDMA status, RLC firmware-memory access, KIQ/MEC command interrupts, GC user shader rate controls, and related registers.
- Lines 9317-9350 define `gc_pspdec` at base address `0x3f000`, including MES/PSP debug/index-data windows and GRBM CAM data aliases.
- Lines 9351-9624 define `gc_gfx_imu_gfx_imudec` at base address `0x38000`. It exposes `regGFX_IMU_C2PMSG_0` through `regGFX_IMU_C2PMSG_47`, IMU message flags/access control, power-management IRQ/mutex registers, RLC command/data/status channels, scratch registers, GTS timestamp/offset registers, interrupt controller registers, clock/doorbell/DPM controls, RLC RAM accessors, fence/core/reset/power-good registers, and IMU data RAM access.
- Lines 9625-9632 define `gc_gfx_imu_gfx_imu_pspdec` at base address `0x3fe00`, containing IMU instruction RAM address/data macros.
- Lines 9633-9751 define `gccacind`, an indexed register address space at base `0x0`. It contains `ixGC_CAC_*` accumulator IDs/control for CP, EA, UTCL2 router/VML/walker/ATCL2, GDS, GE, PMM, GL2C, PH, SDMA, CHC, and RLC counters, followed by transition lookup-table and fixed-pattern performance counter indices.
- Lines 9752-9757 define `secacind`, another indexed address space with `ixSE_CAC_ID` and `ixSE_CAC_CNTL`.
- Lines 9758-9956 define `grtavfsind`, an indexed RTAVFS register file, `ixRTAVFS_REG0` through `ixRTAVFS_REG194`, with one-to-one numeric offsets `0x0000` through `0x00c2`.
- Lines 9957-9971 begin `sqind`, an indexed SQ wave/debug register space. This chunk includes `ixSQ_DEBUG_STS_LOCAL`, `ixSQ_DEBUG_CTRL_LOCAL`, `ixSQ_WAVE_ACTIVE`, `ixSQ_WAVE_VALID_AND_IDLE`, `ixSQ_WAVE_MODE`, `ixSQ_WAVE_STATUS`, `ixSQ_WAVE_TRAPSTS`, `ixSQ_WAVE_GPR_ALLOC`, `ixSQ_WAVE_LDS_ALLOC`, `ixSQ_WAVE_IB_STS`, `ixSQ_WAVE_PC_LO`, `ixSQ_WAVE_PC_HI`, and `ixSQ_WAVE_IB_DBG1`.

## Control Flow

There is no runtime control flow in this chunk. The only effective "flow" is preprocessor inclusion: when this header is included, these macros become compile-time constants used by driver code and SOC15 register-access helpers.

The address-block comments partition the generated constants. Consumer code chooses the access path:

- `reg*` constants are intended for direct GC MMIO access, commonly through AMDGPU/SOC15 register helpers that combine hardware IP, instance, register offset, and `_BASE_IDX`.
- `ix*` constants are intended for indirect/indexed register spaces, such as CAC, RTAVFS, or SQ wave debug access.

## State

The chunk declares no mutable program state. The represented hardware state is external GPU register state:

- Performance counter data/select/control macros identify registers that select events, hold low/high counter values, set filters, and control sampling.
- RLC, CP, power, hypervisor, PSP, and IMU macros identify hardware control/status windows whose reads/writes may change GPU firmware, scheduling, reset, clock, debug, or interrupt behavior.
- Indexed `ix*` macros identify offsets inside indirect address spaces; they are not accompanied by `_BASE_IDX` constants.

Most direct MMIO macros in this chunk have a matching `*_BASE_IDX` value of `1`. This is part of the SOC15 address resolution contract and must match the surrounding IP/base-address tables.

## Dependencies

- Depends on the rest of `gc_11_5_0_offset.h` for the include guard, preceding block context, and following `sqind` entries.
- Semantically paired with GC 11.5.0 mask/default headers, especially similarly named `*_sh_mask.h` and `*_default.h` files, for bit layout and reset/default values. This chunk supplies offsets only.
- Consumers in AMDGPU use these names through register-access macros such as `RREG32_SOC15`, `WREG32_SOC15`, `SOC15_REG_ENTRY_STR`, and indirect wave-read helpers. For example, nearby driver generations read `ixSQ_WAVE_*` constants through `wave_read_ind(...)`.
- Address-block base comments (`gc_perfsdec`, `gc_rlcdec`, `gc_hypdec`, and others) imply dependence on generated ASIC register maps and SOC15 IP discovery/base tables outside this header.

## Risks

- Because this is generated hardware metadata, wrong numeric offsets or `_BASE_IDX` values would compile cleanly but direct reads/writes to incorrect hardware registers.
- The chunk starts mid-block and ends mid-block. Reviewing this range alone cannot prove completeness of `gc_perfddec` or `sqind` families.
- Several names are aliases at the same offset, especially CP hypervisor/non-hypervisor aliases such as `regCP_HYP_PFP_UCODE_ADDR` and `regCP_PFP_UCODE_ADDR`. Consumers must select the alias that matches privilege/context expectations, even though the compiled value is identical.
- Direct and indexed namespaces use different access mechanisms. Accidentally using an `ix*` constant with direct SOC15 MMIO helpers, or a `reg*` constant with an indirect helper, can silently target the wrong address path.
- RLC, IMU, PSP, hypervisor, clock-gating, and power-management registers are high-impact controls. Even though this chunk is declarative, consumers of these macros need sequencing, privilege, firmware-state, and power-state checks elsewhere.

## Unresolved Cross-Chunk References

- The `gc_perfddec` block begins before line 7503, so the earlier part of its performance counter data register families is outside this chunk.
- The `sqind` block continues after line 9971, including additional SQ wave debug/register entries such as later wave control, scratch, TTMP, `M0`, and execution mask macros.
- Bit fields, masks, and default values for all registers are outside this offset header and must be resolved in companion generated headers.
- Runtime access semantics for `reg*` and `ix*` constants are not defined here; they are supplied by AMDGPU register helpers and hardware-specific driver code in other files.
