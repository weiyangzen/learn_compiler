# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h/chunk-3d4bf4f88dce-00001-of-00002_research.md` |
| 2 | 262144-444963 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h/chunk-3d4bf4f88dce-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-3d4bf4f88dce-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`

**Purpose:** This is an AMD GPU register bitfield mask/shift header for VPE 6.1.0. The visible chunk contains only preprocessor definitions: each hardware register field gets a `__SHIFT` and `MASK` macro used by driver code to compose, extract, and update MMIO register values.

**Important symbols/configuration:** The first large block covers `vpe_vpedec` command/control registers: microcode access (`VPEC_UCODE_ADDR`, `VPEC_UCODE_DATA`, checksums/version), F32 thread control (`VPEC_F32_CNTL`), clocks/power (`VPEC_VPEP_CTRL`, `VPEC_CLK_CTRL`, `VPEC_PG_CNTL`, `VPEC_POWER_CNTL`, `VPEC_CLOCK_GATING_STATUS`), global command behavior (`VPEC_CNTL`, `VPEC_CNTL1`, `VPEC_CNTL2`), scheduling/quantum/watchdog, performance counters, CRC, status/error/introspection registers, and eight queue register groups (`VPEC_QUEUE0_*` through `VPEC_QUEUE7_*`). Queue groups expose ring buffer control, base/rptr/wptr addresses, doorbell enable/offset, AQL controls, IB/CMDIB controls, CSA addresses, preemption, skip count, and context status fields.

The visible display-processing blocks define masks for pixel conversion and scaling: `VPCNVC_*` covers surface pixel format, format conversion, alpha/keying, pre/post alpha handling, pre-CSC matrix coefficients, degamma, and floating-point bias/scale fields. `VPDSCL_*` covers scaler coefficient RAM, tap counts, scale ratios/init phases, overscan, recout size/start, line buffer memory control/status, and related timing/window fields. `VPCM_*` begins post color-management controls, including bypass/update-pending, post-CSC coefficients, and gamut remap controls, but the chunk ends mid-definition.

**Dependencies:** This header has no C functions, types, includes, or runtime dependencies in the visible chunk. Its dependency is implicit: it must match companion register-address headers and the AMDGPU/VPE driver code that applies these masks to MMIO register values.

**Integration role:** Driver implementation can use these macros with register read-modify-write helpers to avoid hard-coded bit positions. The queue blocks are especially ABI/binary-tooling relevant because they encode hardware-facing command submission layout: ring buffer pointers, doorbell offsets, VMID fields, preemption bits, and IB address alignment masks.

**Risks:** Incorrect masks or shifts can program the wrong hardware bits, causing hangs, bad DMA addresses, broken power/clock gating, invalid display conversion, or misleading status decoding. Many `RESERVED` fields are defined with masks; consumers should avoid writing arbitrary values into reserved bits unless existing driver patterns explicitly require preserving them. Address fields show alignment constraints, such as `*_RB_RPTR_ADDR_LO` shifted by 2 and `*_IB_BASE_LO` shifted by 5; violating these would truncate low address bits.

**Study notes:** The file appears generated from hardware register specs, so review should focus on consistency and use sites rather than style. Queue register groups are highly repetitive across queues 0-7 with identical field layouts, which helps identify copy/paste or generator errors. The chunk is partial and stops inside `VPCM_GAMUT_REMAP_C13_C14`, so do not treat the visible file as syntactically complete.

### Chunk 2: `chunk-3d4bf4f88dce-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vpe/vpe_6_1_0_sh_mask.h`

Partial view of an AMDGPU ASIC register bitfield header for VPE 6.1.0. This chunk defines C preprocessor constants for register field shifts and masks, not executable logic. The naming pattern is consistent: `REGISTER__FIELD__SHIFT` gives the bit offset, and `REGISTER__FIELD_MASK` gives the already-positioned bit mask.

Purpose: provide ABI/hardware-facing register field metadata for AMD VPE display/video-processing blocks. Callers can compose or extract MMIO register values for color processing, blending, output formatting, CRC/debug, clock/reset, memory power, viewport, and performance-monitoring registers.

Important symbol groups visible here:
- `VPCM_*`: gamut remap coefficients, bias, gamma correction LUTs, RAMA region tables, HDR multiplier, memory power, dealpha, coefficient format, test/debug.
- `VPDPP_*`: display post-processing control, soft reset, CRC values/control, host read throttling.
- `VPMPCC_*` / `VPMPC_*`: multipipe composition, alpha blending, background color, output gamma, gamut remap, shaper LUT, 3D LUT, 1D LUT, output CSC, CRC, bypass background, pending status.
- `VPFMT_*`: output clamp, dynamic expansion, truncation/dither controls, random seeds, clamp format.
- `VPOPP_*`: output pipe control, pipe CRC, top clock gating.
- `VPCDC_*` / `VPEP_*`: clock gating, soft reset, frontend surface/crossbar/viewport config, backend sync, memory power, RBBMIF timeout/status.
- `PERFCOUNTER_*` / `PERFMON_*`: performance counter selection, state, counter values, interrupt/status/ack fields.

Dependencies are implicit and preprocessor-only. The file likely pairs with an address-definition header for the same ASIC block; this chunk contains only masks/shifts, so register offsets and write helpers are unavailable here. It depends on C integer macro semantics and uses `L`-suffixed constants such as `0xFFFF0000L` and `0xFFFFFFFFL`.

Integration role: included by AMD DRM/VPE driver code that writes packed hardware registers. It enables common helper macros to set fields without hardcoding bit positions in implementation files. Because this is register ABI data, correctness matters more than style; generated repetition is expected.

Risks:
- A wrong mask or shift directly misprograms hardware registers and can affect display color, blending, CRC/debug output, power management, clocks, or reset sequencing.
- Many fields are packed two per 32-bit register, commonly low 16 bits plus high 16 bits; off-by-one shifts or mask width errors would silently corrupt adjacent fields.
- Some fields expose status/ack/control in high bits, including `0x80000000L`; signedness can matter if code treats these macros as signed `long` instead of unsigned register values.
- This chunk starts mid-definition (`_C14_MASK`), so the corresponding register context is not visible in the prompt.

Study notes:
- Repeated RAMA region patterns encode LUT offset at bits `0:8`, segment count at `12:14`, second region offset at `16:24`, and segment count at `28:30`.
- LUT programming paths usually expose index, data, and control registers with host/read/write color-selection fields.
- Several blocks have parallel RGB/BGR channel-specific controls; verify channel mapping before using similar-looking `R/G/B` or `Y/Cb/Cr` fields.
- Treat this file as generated hardware description data. Changes should be validated against the ASIC register specification or regenerated source, not hand-edited casually.
