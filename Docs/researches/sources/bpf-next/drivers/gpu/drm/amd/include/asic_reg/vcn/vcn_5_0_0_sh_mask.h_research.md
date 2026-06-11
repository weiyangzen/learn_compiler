# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h/chunk-fc0d115fb1d5-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h/chunk-fc0d115fb1d5-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h/chunk-fc0d115fb1d5-00003-of-00004_research.md` |
| 4 | 786432-820537 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h/chunk-fc0d115fb1d5-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-fc0d115fb1d5-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial header view for AMD VCN 5.0.0 register field definitions, specifically shift and mask macros for the `uvd_uvddec` address block. This chunk is purely preprocessor data: no functions, structs, includes, or executable logic are visible.

Purpose: provides named bit positions and bit masks for programming or decoding VCN/UVD clock-gating and top-control registers. Each field generally appears as a paired `__SHIFT` and `__MASK` macro, e.g. `UVD_CGC_GATE__SYS__SHIFT` with `UVD_CGC_GATE__SYS_MASK`.

Important symbols/configuration:
- Include guard: `_vcn_5_0_0_SH_MASK_HEADER`.
- `UVD_TOP_CTRL`: `STANDARD`, `STD_VERSION`.
- `UVD_CGC_GATE`: clock gate enable bits for blocks such as `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `LMI_UMC`, `VCPU`, `MMSCH`, `LCM0/1`, `MIF`, `VREG`, `PE`, `PPU`.
- `UVD_CGC_CTRL`: dynamic clock mode, gate/off delay fields, and per-block clock-gating mode bits.
- Repeated `*_SUVD_CGC_GATE` families: `AVM`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD`.
- Repeated `*_SUVD_CGC_GATE2` families define secondary gate bits such as `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, and `SIT_NXT_*`.
- Repeated `*_SUVD_CGC_CTRL` families define mode bits for the same SUVD subblocks plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Chunk ends mid-definition at `SMP_SUVD_CGC_CTRL__SITE_`, so the file is incomplete in this prompt.

Dependencies: none visible inside the chunk. It is a standalone macro header intended to be included by driver code or companion generated register-address headers.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. Driver code can use these constants to construct 32-bit MMIO register values, isolate fields from register reads, or configure per-engine clock gating for AMD VCN 5.0.0 hardware.

Risks:
- Values must match hardware documentation exactly; a wrong bit mask can silently program the wrong hardware block.
- Heavy repetition across register families makes copy-generation errors hard to spot manually.
- High-bit masks such as `0x80000000L` depend on consumers treating values as register-width bit patterns, not signed arithmetic values.
- Because this chunk is partial, consumers and later definitions cannot be assessed here.

Study notes:
- Read macros by register prefix first, then field name: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- `*_GATE` appears to represent block-level gate bits, while `*_CTRL` appears to represent mode/control bits for those blocks.
- AV1-related fields are prominent in both primary and secondary SUVD gate/control groups: `SRE_AV1`, `SCM_AV1`, `SIT_AV1`, `SDB_AV1`, `SRE_AV1_ENC`.
- This file should be treated as generated hardware metadata rather than hand-maintained business logic.

### Chunk 2: `chunk-fc0d115fb1d5-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial view of a generated AMD VCN 5.0.0 register bitfield header. This chunk contains only preprocessor `#define`s for register field shifts and masks; there are no functions, structs, includes, or executable logic visible.

Purpose: provide symbolic bit positions and masks for programming AMD VCN/UVD video decode, encode, JPEG, clock-gating, interrupt, ring-buffer, VCPU, LMI, and reset registers. Driver code can combine these constants with MMIO register offsets from companion headers to read, modify, and write hardware registers without hard-coded bit numbers.

Important symbol groups:
- Clock gating and status: `SMP_SUVD_CGC_CTRL`, `SRE_SUVD_CGC_CTRL`, `UVD_SUVD_CGC_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, `UVD_SUVD_CGC_STATUS2`, `CDEFE_SUVD_CGC_GATE`, `CDEFE_SUVD_CGC_GATE2`, `CDEFE_SUVD_CGC_CTRL`.
- Interrupt programming: `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_*2`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`, `UVD_VCPU_INT_ROUTE`.
- Firmware/host communication: `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_JPEG_GPCOM_*`.
- Ring buffers and command paths: `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_JRBC_*`, `UVD_RB_ARB_CTRL`.
- Reset/control/status: `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`.
- VCPU memory/cache control: `UVD_VCPU_CACHE_OFFSET/SIZE*`, `UVD_VCPU_NONCACHE_*`, `UVD_VCPU_CNTL`, `UVD_VCPU_PRID`, `UVD_VCPU_TRCE*`, `UVD_VCPU_IND_*`.
- LMI/addressing: many `UVD_LMI_*_64BIT_BAR_LOW/HIGH` macros expose 64-bit BAR halves; `UVD_LMI_CTRL`, `CTRL2`, `STATUS`, `URGENT_CTRL`, `ADP_SWAP_CNTL`, `MC_CREDITS`, VMID, latency, perfmon, and prefetch controls.
- JPEG decode: `UVD_JPEG_CNTL`, ring pointers/sizes, SPS/tier fields, JPEG interrupts, tiling/address config for GFX8/GFX10, output XY, soft reset, and preemption fence fields.

Dependencies: visible code depends only on the C preprocessor and integer constants. The `L` suffix makes masks long integer constants. Practical consumers likely pair these macros with register-address definitions and AMDGPU helper macros for field insertion/extraction, but those are not present in this chunk.

Integration role: this is ABI/binary-tooling-relevant hardware interface data. It encodes the exact bit layout expected by VCN 5.0.0 firmware and hardware blocks. Kernel driver code using these symbols controls clock/power gating, reset sequencing, ring-buffer setup, interrupt routing/acknowledgement, VMID assignment, memory BARs, JPEG decode setup, and firmware message exchange.

Risks:
- Bitfield mistakes are high impact: a wrong mask or shift can reset the wrong block, miss/acknowledge the wrong interrupt, corrupt ring-buffer addressing, or program invalid memory routing.
- Several registers share similar layouts with different prefixes; copy/paste misuse between `EN`, `STATUS`, and `ACK` groups is easy.
- Ring-buffer base masks such as `0xFFFFFFC0L` and pointer/size masks with shift `0x4` or `0x6` imply alignment requirements; callers must preserve low bits correctly.
- Full-width masks like `0xFFFFFFFFL` should be handled carefully on hosts where `long` width/sign behavior matters, especially in mixed 32/64-bit expressions.
- This chunk starts mid-file, so include guards, address definitions, generation metadata, and neighboring macros are not visible.

Study notes:
- Treat each `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK` pair as a hardware field contract.
- Interrupt groups usually follow the pattern enable/status/ack with near-identical field names; compare masks before assuming they are identical, since some fields differ, such as `GPCOM_INT`.
- `addressBlock` comments divide the file by hardware sub-block: broadcast CDEFE, VCPU decode, LMI adapter, JPEG decode, JPEG SCLK decode, and JRBC.
- The repeated 64-bit BAR `LOW/HIGH` pairs show how hardware receives 64-bit addresses as two 32-bit registers.
- JPEG sections include both decode parameters and memory tiling/address-mode fields, making them relevant to buffer layout and GPU memory compatibility.

### Chunk 3: `chunk-fc0d115fb1d5-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial generated-style AMDGPU register bitfield header for VCN 5.0.0. This chunk defines only C preprocessor constants: each hardware register field has a `__SHIFT` and `__MASK` macro used to pack, clear, or decode MMIO register values. No functions, structs, includes, or executable logic are visible.

Purpose: describe the hardware ABI for VCN/JPEG/UVD register fields. The visible address blocks cover JPEG decoder/JMI/LMI controls, JPEG common interrupt and memcheck registers, clock/power gating, DPG/power status, feature/version reporting, ring-buffer doorbell controls, MMSCH/UMSCH scheduling registers, MES control/status/debug registers, SLMi adapter BAR/VMID controls, context-indirect scratch/clock gating controls, and LMI memcheck/CRC registers.

Important symbol groups:
- JPEG/JMI/LMI: `UVD_JPEG_DEC_PF_CTRL`, `UVD_LMI_JRBC_CTRL`, `UVD_LMI_JPEG_CTRL`, `UVD_JMI_DEC_SWAP_CNTL`, `UVD_JMI_ATOMIC_CNTL`, plus many low/high `64BIT_BAR` fields for memory base addresses.
- Interrupts and errors: `JPEG_SYS_INT_*`, `JPEG_MEMCHECK_SYS_INT_*`, `UVD_MEMCHECK_SYS_INT_*`, `UVD_MEMCHECK_VCPU_INT_*`, with enable/status/ack field sets.
- Power/clock/security: `JPEG_CGC_*`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_RAS_*`.
- Capabilities/versioning: `VCN_FEATURES`, `UVD_VERSION`, `UVD_FW_VERSION`, `UVD_GPUIOV_STATUS`.
- Rings/doorbells: `VCN_*_DB_CTRL`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, `UVD_RB_*PTR*`, `UVD_AUDIO_RB_*PTR`.
- Scheduler/MES: `MMSCH_*`, `VCN_UMSCH_*`, `UMSCH_*`, `VCN_MES_*`; MES registers include instruction/data cache controls, machine-status-like debug/state registers, interrupt data slots, local apertures, and DC aperture controls.

Dependencies are implicit: this header is meant to be paired with register address headers and AMDGPU register access helpers elsewhere. The naming convention assumes consumers know to combine `*_MASK` with `*_SHIFT` when preparing or extracting bitfields.

Integration role: low-level AMDGPU VCN code uses these constants when programming hardware registers for video/JPEG decode/encode, memory mappings, VMID selection, interrupt routing, power management, scheduler setup, and fault reporting. These constants are part of the driver-to-hardware contract; changing a value changes MMIO behavior.

Risks:
- The file is likely generated; manual edits risk silent hardware misprogramming.
- Many 64-bit addresses are split into low/high registers; incorrect ordering or missing alignment shifts can corrupt GPU memory access.
- Several fields use nonzero shifts for pointer/base values, implying alignment requirements visible in masks like `0xFFFFFFC0L`, `0xFFFFF000L`, or `0x007FFFF0L`.
- Some names contain hardware-spec spelling quirks such as `OCCURED` and `DEPRACATED`; consumers may depend on these exact macro names.
- Interrupt status/ack registers are defined, but write semantics are not visible in this chunk, so handling cannot be inferred from masks alone.

Study notes: read this as a register map, not normal application code. The `addressBlock` comments are the best navigation anchors. For any register operation, first find the register address in the companion address header, then use this file’s mask/shift pair to prepare the value. Repeated patterns across enable/status/ack registers are intentional and should be compared carefully rather than refactored by assumption.

### Chunk 4: `chunk-fc0d115fb1d5-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`

Partial view of an AMDGPU VCN 5.0.0 generated register bitfield header. This chunk defines `#define` constants for UVD/VCN memory-check interrupt status and acknowledge registers: bit shifts and masks for low/high address-range violations or read errors across VCN sub-blocks.

Important symbols include:

- `UVD_MEMCHECK_VCPU_INT_STAT__*__SHIFT` and `*_MASK`: VCPU-visible memory-check interrupt status bits.
- `UVD_MEMCHECK_VCPU_INT_ACK__*__SHIFT` and `*_MASK`: matching acknowledge bits for clearing/acknowledging those VCPU memory-check events.
- `UVD_MEMCHECK2_SYS_INT_STAT__*` / `ACK__*`: second memory-check bank for system interrupt status/acknowledge.
- `UVD_MEMCHECK2_VCPU_INT_STAT__*` / `ACK__*`: second memory-check bank for VCPU interrupt status/acknowledge.

The bitfields cover units such as `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_BSP*`, `SRE`, `IDCT`, `MPC`, `LBSI`, `RBC`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`. Each field has a shift value and a corresponding 32-bit mask using an `L` suffix, intended for register read/modify/write logic in AMDGPU driver code.

Dependencies are purely preprocessor-level: this header contributes symbolic constants and does not include functions, types, or runtime logic in this visible chunk. It is likely consumed alongside a companion offset header and AMDGPU register access helpers elsewhere, but those files are not visible here.

Integration role: this file acts as the ABI-facing hardware register description for VCN 5.0.0. Driver code can use these names to test interrupt status bits and write matching ACK bits without hard-coding raw bit positions. The `SYS` and `VCPU` variants differ in bit placement for some fields, so callers must use the register-specific macro family rather than reusing masks across registers.

Risks and notes:

- The chunk begins mid-definition with `HIFT 0x11`, so the first visible line is truncated by the chunk boundary.
- These constants are hardware-contract data; incorrect masks or shifts would cause missed interrupts, incorrect acknowledgements, or writes to reserved bits.
- `STAT` and `ACK` groups mostly mirror each other, which is useful for review but also easy to copy/paste incorrectly.
- `UVD_MEMCHECK2_SYS_*` and `UVD_MEMCHECK2_VCPU_*` assign different bit positions for `MIF_BSP2`, `MIF_BSP3`, scaler, and prefetch fields; treat them as distinct layouts.
- Study this as generated register metadata, not handwritten control flow. The key review task is consistency between field names, shifts, and masks within each register group.
