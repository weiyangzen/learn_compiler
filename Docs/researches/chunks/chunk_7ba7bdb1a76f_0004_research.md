# Chunk Research: chunk_7ba7bdb1a76f_0004

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_offset.h`
Line range: 7443-9947

## Scope

This chunk is a generated-style slice of the GFX 10.1.0 register offset header. It defines preprocessor constants for Graphics Core MMIO register offsets and their matching `_BASE_IDX` selector macros. There are no functions, structs, enums, storage objects, conditionals, or executable statements in this range.

The requested range contains 2,429 visible `#define mm...` lines: 1,215 register offset macros and 1,214 `_BASE_IDX` macros. Every visible `_BASE_IDX` value is `1`. The one-count difference is caused by the last requested line, which defines `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG`; its `_BASE_IDX` is immediately after this chunk.

The chunk begins in the already-open `gc_gfxudec` block, then covers `gc_cprs64dec`, `gc_gusdec`, `gc_gl1dec`, `gc_chdec`, `gc_gl2dec`, several performance counter decode blocks, `gc_rlcdec`, `gc_rlcrdec`, `gc_rlcsdec`, and the beginning of `gc_pwrdec`.

## APIs And Data Defined

This header exports macro constants used by AMDGPU GFX10 and KFD code to address GC 10.1.0 registers:

- `mm<REGISTER>` gives the register offset value, for example `mmRLC_CNTL 0x4c00`.
- `mm<REGISTER>_BASE_IDX` gives the SOC15 register base index paired with that offset; all visible values are `1`.

Major visible register families:

- Tail of `gc_gfxudec` at base address `0x30000`: draw and geometry front-end registers (`VGT`, `GE`, `WD`, `IA`), raster/scissor trap-screen registers (`PA_SC`, `PA_SU`), shader queue trace userdata and SQC controls (`SQ`, `SQC`), texture address/border-color base registers (`TA`), DB occlusion/Z-pass counters, GDS read/write/atomic registers, GCR and SPI remap registers.
- `gc_cprs64dec` at base `0x32000`: MES/CP program-counter, interrupt vector, scratch, queue, GDS backup, VMID, doorbell, and performance-count control offsets.
- `gc_gusdec` at base `0x33000`: GUS I/O flush/status, ATC VM/TLB, UTCL1, GL1A/GL1C, GL2A/GL2C, TCP, TD, TA, CHA/CHC/CHCG, SX, CB, DB, PA, SPI, SQ, RMI, and GRBM status/control offsets.
- `gc_gl1dec`, `gc_chdec`, and `gc_gl2dec`: compact GL1, CH, and GL2 control/status/arbiter/steering register blocks.
- `gc_perfddec` and `gc_perfsdec`: low/high data and select/mode registers for per-block performance counters across CPG, CPF, CPC, RLC, TCP, SQ, SQG, GL1, GL2, SPI, SX, TA, TD, CHA/CHC/CHCG, DB, PA, CB, RMI, GRBM, and GUS.
- `gc_gcatcl2*` and `gc_gcvml2*` performance blocks: ATC L2 and GCMC VM L2 performance counter data, select/mode, and control-result registers.
- `gc_rlcdec` at base `0x3b000`: RLC firmware/control/debug, save/restore memory, safe-mode, clock/power-gating, counters, interrupt, CPAXI, GPM, CAM, SERDES, and doorbell monitor offsets.
- `gc_rlcrdec` at base `0x3b800`: RLC SPP CAM and PACE scratch access offsets.
- `gc_rlcsdec` at base `0x3b980`: RLCS decoder, exception/general registers, CGCG/status, SMU clock/status, deep-sleep control, power-gating status/readback, interrupt handshake, WGP status/read, CP/SPM interrupt, bootload, auxiliary, SQTT mode, UTCL2, doorbell, and EDC control offsets.
- Start of `gc_pwrdec` at base `0x3c000`: CGTS shader-array/quad state-machine controls, clock-monitor delay controls, TCC disable/status controls, SPI CGTS clock control, and initial per-WGP/CU SIMD/TATD/TCP power-control registers.

Two visible offset aliases share exact register values:

- `mmCP_MES_INTR_ROUTINE_START` and `mmCP_MES_MTVEC_LO` both use `0x2801`.
- `mmRLC_GPM_STAT` and `mmRLC_RLCS_GPM_STAT` both use `0x4e6e`.

## Control Flow

There is no runtime control flow in this chunk. Inclusion of the header only makes macro constants available to translation units. There are also no preprocessor branches inside the requested range.

The only ordering is the generated register-map order:

1. Continue the `gc_gfxudec` block that started before line 7443.
2. Define complete or near-complete decode blocks for CP/MES, GUS, GL1, CH, GL2, performance counters, RLC, RLCR, and RLCS.
3. Start the CGTS-heavy `gc_pwrdec` block and stop mid-instance at line 9947.

Runtime sequencing, polling, lock ordering, and register programming decisions are all in consumers such as GFX, gfxhub, SDMA, KFD, and SR-IOV code that include this header.

## State And Data Effects

This chunk has no direct state effects. It does not read or write hardware, allocate memory, mutate driver state, or synchronize with locks.

The macros indirectly describe hardware state surfaces. When used with register accessor helpers, they can affect or observe:

- draw/dispatch and geometry state through VGT, GE, WD, IA, and CP/MES registers;
- shader trace, shader queue, wave limiting, and SPI configuration state;
- depth/color counters and GDS read/write/atomic state;
- GPU memory translation and cache/TLB behavior through GUS, ATC, UTCL1, GL1, GL2, TCP, and GCMC VM L2 registers;
- performance counter selection, mode, and data readback for many GC subblocks;
- RLC firmware, power management, save/restore, interrupt, clock-gating, and power-gating state;
- CGTS power/clock state for shader arrays, quads, WGPs, CUs, SIMD, TATD, TCP, and TCC disable controls.

Because these are offset definitions only, bit meanings and safe read/write policies must come from the matching shift/mask header and from consumer code.

## Dependencies

Visible and inferred dependencies:

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_10_1_0_sh_mask.h` provides the shift and mask definitions corresponding to these offset macros.
- `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v10_0.c`, `gfxhub_v2_0.c`, `mxgpu_nv.c`, `nv.c`, SDMA code, and AMDKFD GFX10/KFD queue-management code include this offset header and/or the matching shift/mask header.
- SOC15 AMDGPU register helpers depend on the `mm...` and `_BASE_IDX` macro pairing to select the correct IP base and offset when issuing MMIO reads/writes.
- The generated header format depends on the external ASIC register database. The source tree alone cannot prove that each numeric offset matches the silicon register specification.
- Consumers must include the correct ASIC-family offset header. These macro names live in the global preprocessor namespace and are not type-checked.

## Risks And Invariants

- The important generated-header invariant is one offset macro plus one `_BASE_IDX` macro for each register. Inside this chunk the final pair is split at the line-range boundary: the offset is visible, while `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG_BASE_IDX` is outside the requested range.
- Every visible `_BASE_IDX` value is `1`. A wrong base index would route accesses through the wrong SOC15 register base even if the offset literal were correct.
- The first line starts in the middle of `gc_gfxudec`; earlier registers in that address block, including CP EOP/draw/dispatch and the beginning of VGT state, are outside this chunk.
- Repetition across performance-counter blocks and CGTS WGP/CU controls makes generation or copy errors hard to spot by name alone. Consumers often differ only by block prefix or counter instance number.
- Alias offsets are intentional-looking but risky for automated analysis: `CP_MES_INTR_ROUTINE_START`/`CP_MES_MTVEC_LO` and `RLC_GPM_STAT`/`RLC_RLCS_GPM_STAT` should not be treated as duplicate-definition mistakes without checking the register database.
- Incorrect offsets in draw, CP/MES, VM/cache, or RLC controls can produce severe failures: bad command processing, failed GPU initialization, broken queue scheduling, incorrect performance data, GPU hangs, or power-management regressions.
- Offset definitions must stay synchronized with `gc_10_1_0_sh_mask.h`; a correct mask applied to the wrong offset is still a hardware programming bug.
- This file contains no access policy metadata. Read-only, write-only, write-one-to-clear, indirect, timing-sensitive, or firmware-owned registers are indistinguishable at this layer.

## Unresolved Cross-Chunk References

- The `gc_gfxudec` address-block comment and base address are before this chunk, at lines 7011-7012; line 7443 starts well into that block.
- Earlier `gc_gfxudec` CP, VGT, and related registers before `mmVGT_STRMOUT_BUFFER_FILLED_SIZE_0` are outside this chunk.
- The `_BASE_IDX` macro for `mmCGTS_SA0_WGP00_CU1_TATD_CTRL_REG` appears immediately after the requested range, followed by the rest of `gc_pwrdec`.
- Later CGTS WGP/CU power-control entries and any following address blocks are outside this chunk.
- File-level include guards, license/header context, earlier register blocks, later register blocks, and the final `#endif` are outside this range.
- Bit-level fields, reset values, reserved bits, access restrictions, and sequencing requirements require `gc_10_1_0_sh_mask.h`, consumer driver code, and hardware documentation.
