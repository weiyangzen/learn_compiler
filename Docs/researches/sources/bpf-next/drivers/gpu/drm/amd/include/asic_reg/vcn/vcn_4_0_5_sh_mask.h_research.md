# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h/chunk-cd984bcab939-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h/chunk-cd984bcab939-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h/chunk-cd984bcab939-00003-of-00004_research.md` |
| 4 | 786432-912936 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h/chunk-cd984bcab939-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-cd984bcab939-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`

This chunk is an AMDGPU register bitfield header for VCN 4.0.5, specifically shift and mask constants for UVD/VCN clock-gating control registers. It is guarded by `_vcn_4_0_5_SH_MASK_HEADER` and contains no functions or types, only `#define` constants generated or maintained as hardware register metadata.

Important symbols are grouped by register comments such as `UVD_CGC_GATE`, `UVD_CGC_CTRL`, many `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` blocks. Each field generally has paired macros:

- `REGISTER__FIELD__SHIFT`: bit position.
- `REGISTER__FIELD_MASK`: bit mask for the same field.

The visible fields cover clock gating for decode/encode/video sub-blocks: `SYS`, `UDEC`, `MPEG2`, `REGS`, `RBC`, `LMI_MC`, `VCPU`, `MMSCH`, `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `ENT`, `IME`, `EFC`, `SAOE`, `FBC_PCLK`, `FBC_CCLK`, AV1/VP9/HEVC/H264-specific blocks, `MPBE0`, `MPBE1`, `MPC1`, `CDEFE`, and `SIT_NXT_*`.

Dependencies are intentionally minimal: this header depends only on the C preprocessor and is meant to be included by AMDGPU driver code that reads, writes, or composes MMIO register values. It likely pairs with a corresponding address-offset header, but that file is not visible in the chunk.

Its integration role is hardware ABI-adjacent: these constants encode the bit layout expected by VCN 4.0.5 silicon. Driver clock-gating logic can use them to set or clear precise sub-block gates without hard-coded numeric literals in implementation files.

Risks are mostly correctness and maintainability risks. A wrong shift or mask can gate the wrong hardware block, leave a block powered unexpectedly, or break video decode/encode power management. Many blocks repeat identical layouts under different register prefixes, so copy/paste or generation errors are plausible. Some visible `*_GATE2` blocks define shifts such as `SMPN_ENC`/`SMPN_DEC` but, in the visible portion, not all corresponding masks are present for every prefix; that may be intentional or may appear later outside this chunk.

Study notes: treat this as register schema, not executable logic. Verify any use by matching `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` pairs, and cross-check against the VCN 4.0.5 hardware register spec or generated source. For compiler/build research, this file contributes many preprocessor constants and no symbols to link-time ABI.

### Chunk 2: `chunk-cd984bcab939-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.5 register bitfield header. It defines `#define` constants for register field shifts and masks, with no functions, types, includes, or executable logic visible. The file is meant to be consumed by AMDGPU/DRM register programming code that reads or writes VCN/UVD hardware registers.

Important symbol groups visible here:

- `*_SUVD_CGC_CTRL`: repeated clock-gating control fields for blocks such as `SAOE`, `SCM`, `SDB`, `SIT`, `SMPA`, `SMP`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, and `UVD`. Most share identical mode bits for sub-blocks like `SRE_MODE`, `SIT_MODE`, `SMP_MODE`, `AVM_0_MODE`, `SIT_NXT_*`, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Interrupt control/status/ack groups: `UVD_VCPU_INT_EN`, `UVD_VCPU_INT_ACK`, `UVD_SYS_INT_EN`, `UVD_SYS_INT_STATUS`, `UVD_SYS_INT_ACK`, `UVD_SUVD_INT_*`, and `UVD_SUVD_INT_*2`. These map individual interrupt sources to enable/status/ack bits, including ring-buffer interrupts, firmware-driver messages, SUVD events, AVM, clock switch, MIF, and semaphore timeout faults.
- Command/mailbox and GPCOM fields: `UVD_GPCOM_*`, `UVD_IOV_MAILBOX*`, `UVD_STATUS`, and `UVD_GPCOM_VCPU_CMD` define command/data payload layout and status flags.
- Ring buffer and job registers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, numbered RB variants, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_*`, `UVD_JOB_START`, and `UVD_JOB_DONE` expose base-address alignment, size fields, write-pointer polling, arbitration, and buffer status.
- Reset and clock status groups: `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`, and `UVD_SUVD_CGC_STATUS2`.
- VCPU/cache configuration: `UVD_VCPU_CACHE_OFFSET*`, `UVD_VCPU_CACHE_SIZE*`, `UVD_VCPU_NONCACHE_*`, `UVD_VCPU_CNTL`, trace/indirect access registers, and VMID mapping registers.
- Decode/memory path blocks: address-block comments identify `uvd_ecpudec`, `uvd_uvd_mpcdec`, `uvd_uvd_rbcdec`, and `uvd_lmi_adpdec`. LMI definitions include many low/high 64-bit BAR registers for RE/IT/MP/CM/DB/RBC/VCPU/MIF surfaces and control/status/perf counters.

Dependencies are implicit: consumers need the matching register-address header and helper macros or manual bit operations to combine these masks/shifts with MMIO register accesses. This file itself only provides bit layout constants.

Integration role: this is ABI/binary-tooling-relevant hardware metadata. Driver code depends on these exact numeric values to program firmware, ring buffers, interrupts, memory BARs, clock gating, reset sequencing, and decode pipeline behavior for the VCN 4.0.5 ASIC generation.

Risks:

- Bit positions are hardware-contract values; a wrong mask or shift can cause silent misprogramming, hangs, bad interrupt handling, or memory access faults.
- Many repeated `*_SUVD_CGC_CTRL` layouts look mechanically generated. Copy/paste drift is hard to spot, especially where some blocks omit fields such as `AVM_0/1` and `SIT_NXT_*` in `UVD_MPBE0/1`.
- Several masks use high bits such as `0x80000000L`; consumers should use unsigned-aware operations where needed.
- Address fields encode alignment, for example ring-buffer base low fields shift by `0x6` and mask with `0xFFFFFFC0L`; callers must preserve required alignment.

Study notes: read this as a register schema, not handwritten driver logic. Pair each `*_MASK` with its `*_SHIFT`; fields ending in `_EN`, `_ACK`, `_STATUS`, `_SOFT_RESET`, `_CLK`, `_VMID`, `BAR_LOW/HIGH`, and `RB_*` signal the main hardware control surfaces. The address-block comments are useful anchors for grouping definitions by hardware submodule.

### Chunk 3: `chunk-cd984bcab939-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`

This chunk is a generated-style AMD GPU register bitfield mask header for VCN 4.0.5, focused on UVD/VCN video, JPEG decode/encode, memory-interface, power-management, interrupt, and UMSCH/MES control registers. It contains only C preprocessor `#define`s for field shifts and masks; there are no functions, structs, or executable logic in the visible portion.

Important symbols are organized by `// addressBlock:` comments and register-name prefixes. The visible blocks include `uvd_jpegnpdec`, `uvd_uvd_jrbc_dec`, `uvd_uvd_jmi_dec`, `uvd_uvd_jpeg_common_dec`, `uvd_uvd_jpeg_common_sclk_dec`, `uvd_uvd_pg_dec`, `uvd_vcn_umsch_dec`, and the start of `uvd_vcn_cprs64dec`. Each register field generally has paired macros like `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, for example `UVD_JPEG_INT_EN__TIMEOUT_ERR_EN__SHIFT` / `_MASK`, `UVD_JMI_DEC_SWAP_CNTL__JPEG_RD_MC_SWAP__SHIFT` / `_MASK`, and `VCN_FEATURES__HAS_AV1_DEC_MASK`.

The visible configuration surface covers several hardware concerns: JPEG ring-buffer base/read/write/size fields, JPEG SPS/image format fields, JPEG interrupt enable/status bits, JRBC ring/IB control and timeout status, VMID routing for read/write clients, 64-bit BAR low/high address fields, memory-check clamping and safe-address controls, JPEG clock-gating and soft-reset status, UVD/JPEG power-gating state, register filtering/privacy bits, page-fault status and clear bits, VCN ring doorbell controls, UMSCH mailbox/interrupt/ring controls, and MES control/status/debug CSR-like registers.

Dependencies are implicit rather than textual: this header is meant to be included by AMD DRM driver code that programs MMIO registers using these masks and shifts. It depends on companion register offset/address headers or generated ASIC register headers not shown here; this file only defines bit positions, not register addresses or access helpers.

Its integration role is ABI/binary-tooling relevant because these constants define the exact bit layout used when driver code composes or decodes hardware register values. Mistakes here can affect firmware loading, GPU video/JPEG decode/encode operation, VMID isolation, interrupt routing, power-gating sequencing, memory fault handling, or SR-IOV behavior.

Risks are mostly around correctness and generated-header drift. Masks and shifts must match silicon documentation exactly; a one-bit mismatch can silently program the wrong hardware field. Several similarly named blocks repeat patterns for decode/encode, JPEG/JPEG2, JRBC/EJRBC, and low/high 64-bit BAR pairs, so copy-paste or generator errors are hard to notice by inspection. The chunk also starts mid-definition and ends truncated at `#def`, so this is not a complete view of the file and cannot establish include guards, provenance comments, or all register fields.

Study notes: read this as a register-field dictionary, not as normal C logic. The naming convention is the main structure: `REGISTER__FIELD__SHIFT` gives the right-shift amount, and `REGISTER__FIELD_MASK` gives the unshifted field mask in the 32-bit register. Pay special attention to fields with security or isolation impact, such as `*_VMID`, `*_MEMCHECK_*`, `UVD_REG_FILTER_EN`, `UVD_PF_STATUS`, and SR-IOV-related `UVD_JPEG_IOV_ACTIVE_FCN_ID`. For hardware bring-up or debugging, the most operationally useful clusters here are interrupt enable/status/ack macros, reset/status macros, ring pointer/doorbell macros, and 64-bit BAR address pairs.

### Chunk 4: `chunk-cd984bcab939-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_5_sh_mask.h`

This chunk is a generated-style AMDGPU VCN 4.0.5 register bitfield mask header. It contains C preprocessor `#define`s for register field shifts and masks, used by driver code to pack, update, and decode memory-mapped hardware registers without hard-coded bit arithmetic at call sites.

Important symbol groups visible here:

- `VCN_MES_*`: MES local scratch, interrupt data, DC aperture base/mask/control, instruction/data cache base and bound registers. The aperture controls repeat for indices `0..15`, with `VMID` in bits `0..3` and `BYPASS_MODE` at bit `4`.
- `UVD_LMI_MMSCH_*`: MMSCH non-cacheable 64-bit BAR low/high registers, VMID packing for NC channels `0..7`, MMSCH coherency/VM/client/swap/drop controls, and MMSCH LMI status bits.
- `UVD_CGC_*`: clock/memory gating controls for VCN/UVD subblocks such as `LMI_MC`, `MPC`, `MPRD`, `WCB`, `UDEC_*`, `SYS`, `VCPU`, `MIF`, `LCM`, `MMSCH`, and `MPC1`.
- `UVD_SW_SCRATCH_00..15`: full-width software scratch register data fields.
- `UVD_IH_SEM_CTRL`: interrupt-handler/semaphore stall and status fields plus VMID, user data, and ring ID placement.
- `UVD_GPCNT*` and `UVD_VCPU_CACHE_MISS*`: indirect performance/cache-miss counter controls and status fields.
- `UVD_LMI_*`: large set of local memory interface controls for CRCs, swap settings, VMID routing, cache control, arbitration, burst/write-combine behavior, isochronous ranges, clean/drop status, 40-bit/64-bit BARs, coherency, latency monitoring, and memory-check interrupt status/ack registers.
- `UVD_MEMCHECK2_*`: paired status/ack bit definitions for SYS and VCPU memory-check errors across clients such as `CM`, `DB`, `MIF`, `IDCT`, `MPC`, `LBSI`, `RBC`, `BSP`, `SCLR`, `SCLR2`, and `PREF`.

Dependencies are purely preprocessor-level: this chunk declares constants and does not include functions, structs, or headers. It depends on consumers using the matching register address header and AMDGPU register access helpers elsewhere. The `__SHIFT` and `_MASK` naming convention is the ABI-like contract: changing values would directly change hardware programming behavior.

Integration role: this header is part of AMD DRM ASIC register metadata. Driver code can compose register values by shifting field values by `__SHIFT` and masking with `_MASK`, or decode register reads by applying the mask and shift. It is especially relevant to low-level firmware setup, VMID/aperture programming, memory/cache policy, clock gating, interrupt/status handling, and hardware diagnostics for VCN/UVD blocks.

Risks and cautions:

- The chunk starts mid-token (`ine VCN_MES_LOCAL_SCRATCH_APERTURE...`), so the first visible line is incomplete and should not be treated as a valid definition in isolation.
- Some visible fields have only `__SHIFT` definitions and no corresponding `_MASK` in this chunk, likely because the field width is unavailable or defined elsewhere in the full file; do not assume masks for those fields.
- Many repeated registers encode packed 4-bit VMIDs or low/high address halves. Off-by-one channel selection, wrong low/high pairing, or using a 32-bit BAR macro for a 40/64-bit address path would produce subtle hardware faults.
- Status and ACK registers mirror each other but are not interchangeable; writing status masks where ACK masks are expected could fail to clear interrupts or acknowledge the wrong source.
- Constants use `L` suffixes and 32-bit-looking masks. Consumers should preserve intended unsigned/register-width behavior when combining with wider address values.

Study notes: read this file as machine-generated register schema rather than handwritten logic. The main skill is recognizing register families and recurring field layouts: aperture arrays, VMID nibbles, BAR low/high pairs, clean/drop/status/ack pairs, and client-specific LMI controls. For compiler or tooling work, this is useful input for macro parsing, symbol indexing, register-schema extraction, and detecting incomplete or asymmetric shift/mask definitions.
