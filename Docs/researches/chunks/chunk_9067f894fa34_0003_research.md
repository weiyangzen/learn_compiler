# Chunk Research: chunk_9067f894fa34_0003

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_offset.h`
Line range: 4985-7279

## Scope

This chunk is the final slice of the generated GFX9 GC register-offset header. It contains C preprocessor constants only: no functions, structs, enums, inline helpers, or executable statements. The range starts in the middle of the `gc_gfxudec` address block that began earlier in the file, then covers complete later address blocks through the closing `#endif`.

The visible data defines 1,320 register names: 911 normal `mm*` MMIO register offsets, their 911 matching `*_BASE_IDX` constants, and 409 `ix*` indirect register offsets. Every visible `mm*` base-index macro in this range has value `1`. The `ix*` register constants do not have `*_BASE_IDX` partners because they are offsets inside named indirect register spaces.

## APIs And Data Defined

- The exported API is a set of macro names consumed by AMDGPU GC/GFX9 code, for example `mmSQ_THREAD_TRACE_BASE`, `mmRLC_CNTL`, `mmCGTS_SM_CTRL_REG`, `mmMC_VM_FB_SIZE_OFFSET_VF0`, `ixGC_CAC_CNTL`, `ixSQ_WAVE_STATUS`, and `ixDIDT_SQ_CTRL0`.
- For `mm*` macros, the offset macro and its `*_BASE_IDX` macro form a pair. Consumers combine the offset with a SOC15 GC segment selected by the base index.
- For `ix*` macros, the numeric value is an indirect-register index in a specific address block such as `gccacind`, `sqind`, or `didtind`; the same small numeric value can be valid in several indirect spaces.
- The first 160 lines continue `gc_gfxudec` from the previous chunk. Visible families include PA_SC trap-screen counters, SQ thread-trace controls and status, SQC cache/writeback controls, TA CS border-color base address, DB occlusion and Z-pass counters, GDS read/write/atomic/OA controls, and SPI config controls.
- Complete visible `mm*` address blocks include:
  - `gc_perfddec` at base address `0x34000`, defining CP/CPC/CPF/CPG/SPI/SQ/TA/TCP/TCC/TD/GRBM/GUI/PA/SC/SX/DB/CB/GDS/VGT/IA/RMI performance counter data registers.
  - `gc_utcl2_atcl2pfcntrdec` and `gc_utcl2_vml2prdec` at `0x35400` and `0x35420`, defining ATC L2 and MC VM L2 performance counter low/high result registers.
  - `gc_perfsdec` at `0x36000`, defining performance-counter select and control registers corresponding to the counters in `gc_perfddec`.
  - `gc_utcl2_atcl2pfcntldec` and `gc_utcl2_vml2pldec` at `0x37500` and `0x37530`, defining UTCL2/VM L2 performance-counter configuration, result select, and result control registers.
  - `gc_rlcpdec` at `0x3b000`, defining RLC control, status, save/restore, GPM, CPG, SRM, CGCG, firmware, trap, debug, interrupt, and virtualization-related registers.
  - `gc_pwrdec` at `0x3c000`, defining CGTS and CGTT clock/power-gating control registers for graphics subblocks.
  - `gc_ea_pwrdec` at `0x3c000`, defining `mmGCEA_CGTT_CLK_CTRL`.
  - `gc_utcl2_vmsharedhvdec` at `0x3ea00`, defining VF framebuffer size/offset registers and VM/UTCL2 shared clock control.
  - `gc_hypdec` at `0x3e000`, defining CP hypervisor firmware-address/data registers and RLC GPU IOV/scheduler status and VF error/status controls.
- Complete visible indirect address blocks include:
  - `gccacind`, defining GC CAC control, override, weight, accumulator, SMU message, status, and override registers.
  - `secacind`, defining SE CAC control and override registers.
  - `sqind`, defining SQ wave/debug inspection registers, TTMP/M0/EXEC wave registers, and several interrupt-word aliases.
  - `didtind`, defining DIDT control, stall, tuning, weight, EDC, overflow, rolling power delta, and stall-event counters for SQ, DB, TD, TCP, and DBR units.

## Control Flow

There is no runtime control flow in this chunk. The macros influence execution only after other driver code includes the header and passes the constants to register access helpers.

The normal consuming flow is:

1. A GFX9 source file includes `gc/gc_9_0_offset.h`, often with `gc/gc_9_0_sh_mask.h`.
2. Code names a register symbol directly or through token-pasting register-list macros.
3. SOC15 helpers such as `RREG32_SOC15`, `WREG32_SOC15`, or related GC accessors combine the `mm*` offset with the base segment selected by `*_BASE_IDX`.
4. Indirect helpers such as DIDT/CAC/SQ indexed accessors use `ix*` constants as indices into an indirect register aperture.

A bad constant therefore changes control flow indirectly by causing later initialization, power management, debugging, virtualization, or performance-monitor code to read or write the wrong hardware register.

## State And Data Effects

- The chunk has no mutable software state and performs no I/O by itself.
- Its constants are compile-time data for deriving GC hardware register addresses or indirect-register indices.
- Runtime state affected by consumers includes SQ thread tracing, shader wave debug state, GDS atomics and OA controls, DB occlusion/Z-pass counters, GC performance counters and selectors, RLC firmware/save-restore/control state, clock-gating and power-gating state, VM/FV framebuffer aperture state, hypervisor/IOV status, CAC power estimates, and DIDT dynamic power-throttling controls.
- The `*_BASE_IDX` value is part of address derivation. In this chunk all visible `mm*` pairs select base index `1`; changing that while leaving the offset intact would still redirect MMIO.
- The indirect `ix*` state is namespace-sensitive. For example, `0x0000` names `ixGC_CAC_CNTL`, `ixSE_CAC_CNTL`, and `ixDIDT_SQ_CTRL0` in different indirect spaces, so callers must use the matching indirect accessor path.

## Dependencies

- The file-level include guard `_gc_9_0_OFFSET_HEADER` opens before this chunk and closes at the end of this chunk.
- The matching bitfield header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_0_sh_mask.h`; it supplies masks and shifts for fields in many registers whose offsets are defined here.
- Direct users found in this tree include GFX9, SOC15, PSP, GFXHUB, KFD, MXGPU, and Vega10 power-management code, such as `sources/linux/drivers/gpu/drm/amd/amdgpu/gfx_v9_0.c`, `sources/linux/drivers/gpu/drm/amd/amdgpu/soc15.c`, `sources/linux/drivers/gpu/drm/amd/amdkfd/kfd_mqd_manager_v9.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega10_inc.h`.
- The DIDT `ixDIDT_*` constants are consumed by power-management code through DIDT-specific access paths and configuration tables, including `RREG32_DIDT`, `WREG32_DIDT`, and `GPU_CONFIGREG_DIDT_IND` users.
- Absolute MMIO addresses depend on SOC15 base-address tables/macros outside this file. This header provides offsets and base-index selectors, not the final physical address calculation.
- This generated header sits beside related GC register-map headers such as `gc_9_0_default.h`, `gc_9_0_sh_mask.h`, and other ASIC variants (`gc_9_1_offset.h`, `gc_9_2_1_offset.h`, `gc_9_4_*_offset.h`, `gc_10_*_offset.h`, and later).

## Risks And Invariants

- Exact generated-register-map fidelity is the central invariant. A one-value change can compile cleanly while programming the wrong GC register.
- Offset/base-index pairs must stay paired for every `mm*` register. All `mm*` register names visible in this chunk have matching visible `*_BASE_IDX` entries, but the chunk starts after earlier registers in the same `gc_gfxudec` block.
- Duplicate numeric offsets are intentional in indirect spaces and aliases. Examples include many `ixSQ_INTERRUPT_WORD_*` names sharing `0x20c0`, and small offsets reused independently by `gccacind`, `secacind`, `sqind`, and `didtind`.
- Performance-counter register groups are highly repetitive. Copy/paste or regeneration drift between data registers in `gc_perfddec` and selector/control registers in `gc_perfsdec` could silently mismatch counters and selectors.
- RLC, power, hypervisor, VM, CAC, and DIDT registers are high-risk operational surfaces. Wrong offsets in these families can affect firmware control, GPU reset/save-restore, power throttling, SR-IOV/virtualization status, or clock gating.
- Token-pasting consumers depend on exact macro spelling, including prefixes (`mm` vs `ix`) and suffixes (`_BASE_IDX`, `_LO`, `_HI`, `_SELECT`, `_CTRL`). Renaming is an ABI break for in-tree C code.
- Because the file is generated-style data, manual edits are risky unless reconciled with the hardware register source database.

## Unresolved Cross-Chunk References

- Lines before 4985 contain the header license, include guard opening, earlier GC address blocks, and the beginning of `gc_gfxudec` at line 4533 with base address `0x30000`. The semantic start of the first visible block is therefore outside this chunk.
- Earlier `gc_gfxudec` registers include the rest of PA/SC, VGT, WD, CP, GRBM, and related families that surround the opening visible macros.
- Field-level meanings, masks, and shifts are outside this chunk in `gc_9_0_sh_mask.h`; this chunk alone cannot validate bit semantics.
- SOC15 base-address definitions and register access helper implementations are outside this file, so final absolute addresses and accessor behavior are inferred from consumers rather than defined here.
- The generator or authoritative ASIC register database is not present in the chunk, so the reasons for reserved gaps, aliases, and exact block ordering remain external.
