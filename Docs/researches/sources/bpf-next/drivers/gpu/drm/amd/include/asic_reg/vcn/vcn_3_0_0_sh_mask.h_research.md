# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`
Chunk count: 3

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h/chunk-9cccc3320739-00001-of-00003_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h/chunk-9cccc3320739-00002-of-00003_research.md` |
| 3 | 524288-575685 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h/chunk-9cccc3320739-00003-of-00003_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-9cccc3320739-00001-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`

**Purpose:** Generated-style AMDGPU register bitfield header for VCN 3.0.0. This chunk defines `__SHIFT` and `__MASK` macros for many multimedia/video/JPEG hardware registers, allowing driver code to pack, extract, and test specific register fields without hard-coded bit arithmetic.

**Important symbols/configuration:** The file is guarded by `_vcn_3_0_0_SH_MASK_HEADER` and contains only preprocessor constants. Visible address blocks cover MMSCH scheduler/control registers, JPEG decode/encode engines, JRBC ring-buffer command processors, JMI/LMI memory-interface controls, JPEG common interrupt/reset/clock-gating registers, UVD power-gating/status registers, and the start of UVD decoder registers. Notable groups include interrupt enable/status/ack masks, ring buffer pointers/sizes, VMID fields, 64-bit BAR low/high register fields, clock/power gating controls, page-fault/security status bits, feature flags in `VCN_FEATURES`, and reset/status bits such as `UVD_SOFT_RESET`.

**Dependencies:** No includes or code dependencies are visible. The macros are meant to be paired with matching register address definitions from nearby AMD ASIC register headers and consumed by AMDGPU/DRM C code through normal preprocessor inclusion.

**Integration role:** This is ABI/binary-tooling-relevant hardware contract data: mask and shift values define how the driver programs MMIO registers for VCN/JPEG scheduling, memory access, virtualization, interrupts, power management, and reset sequencing. Consumers likely combine these constants with register read/write helpers to set fields consistently across chip-specific paths.

**Risks:** Values are hardware-specific and brittle; a single wrong mask or shift can corrupt unrelated register fields. Several names visibly contain `FUNCTINO_ID`/`NEXT_FUNCTINO_ID`, likely preserving generated register-spec spelling; “fixing” those names would break consumers. This chunk ends mid-definition at `UVD_SOFT_RESET__VCPU_VCLK_RESET_STATUS_MASK`, so the file is incomplete here and later definitions cannot be assessed. The `L` suffix makes constants signed-long typed in C contexts, so call sites should avoid assumptions about narrower integer types.

**Study notes:** Treat this as generated register metadata, not hand-authored logic. Study it by address block: MMSCH for scheduler/SR-IOV state, JPEG/JRBC for decode/encode command rings and preemption, JMI/LMI for memory routing/VMID/swap/clamping, common JPEG for interrupts/resets/clock gating, and UVD PG/UVDDEC for power and core status. Cross-check any register programming code against both the mask and shift macros instead of relying on field names alone.

### Chunk 2: `chunk-9cccc3320739-00002-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`

Partial chunk of an AMD DRM VCN 3.0.0 register bitfield header. It defines C preprocessor constants for register field shifts and masks, using the naming pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. No executable code, types, functions, includes, or conditional compilation are visible.

**Purpose:** provide bit positions and masks for programming VCN/UVD hardware registers. The visible chunk covers soft reset, clock gating, interrupt routing/status/acknowledge, ring buffer setup, VCPU cache/non-cache layout, MPC/RBC controls, LMI memory interface windows, VMID fields, memory power-state controls, scratch registers, and memcheck interrupt/error fields.

**Important symbols/configuration:**
- Reset/control: `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_VCPU_CNTL`, `UVD_ENGINE_CNTL`.
- Clock gating: `UVD_CGC_GATE`, `UVD_CGC_STATUS`, `UVD_CGC_CTRL`, `UVD_SUVD_CGC_*`, `UVD_CGC_MEM_*`, with per-block masks for `SYS`, `UDEC`, `MMSCH`, `MPC`, `MIF`, `VCPU`, codec-specific AV1/VP9/HEVC/H264 paths, and memory LS/DS/SD enable bits.
- Interrupts: paired enable/status/ack masks for `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, plus secondary `*_INT_*2` registers.
- Command/mailbox paths: `UVD_GPCOM_VCPU_*`, `UVD_GPCOM_SYS_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_IOV_MAILBOX*`.
- Ring buffers: `UVD_RB_BASE_LO/HI`, `UVD_RB_SIZE`, `UVD_RB_RPTR/WPTR`, repeated for rings 2-4, output ring, audio ring, and RBC ring/IB controls.
- Memory/LMI: many `*_64BIT_BAR_LOW/HIGH` fields split addresses into low/high 32-bit halves; VMID and coherency controls appear in `UVD_LMI_*_VMID`, `UVD_LMI_CTRL`, `UVD_LMI_CTRL2`, `UVD_LMI_MMSCH_CTRL`.
- Diagnostics/perf: `UVD_VERSION`, `UVD_MPEG2_ERROR`, `UVD_LMI_STATUS`, `UVD_LMI_PERFMON_*`, `UVD_MEMCHECK_SYS_INT_*`.

**Dependencies:** none are visible inside this chunk beyond the C preprocessor. Consumers must combine these masks/shifts with matching register address definitions from other headers or source files not shown here.

**Integration role:** this file is an ABI/binary-tooling-relevant hardware contract layer. Driver code can form register values by shifting field values by `__SHIFT`, masking with `_MASK`, and using MMIO register access helpers elsewhere. The `addressBlock:` comments divide the generated definitions by hardware block, including `uvd0_ecpudec`, `uvd0_uvd_mpcdec`, `uvd0_uvd_rbcdec`, `uvd0_lmi_adpdec`, and `uvdctxind`.

**Risks:** bit positions and masks are hardware-sensitive; a single wrong value can reset, gate, interrupt, or address the wrong VCN block. Several fields cover full 32-bit values (`0xFFFFFFFFL`), so signedness and word width assumptions matter in consumers. Address low fields often require alignment, e.g. ring base low shifts by `0x6` and masks with `0xFFFFFFC0L`. The chunk begins and ends mid-file, so header guards, includes, surrounding register groups, and final completeness are not visible.

**Study notes:** read this as generated register metadata, not handwritten logic. Group related `EN`, `STATUS`, and `ACK` registers together when tracing interrupt flows. For memory programming, track low/high BAR pairs, VMID fields, coherency bits, and swap controls as one configuration set. For ring-buffer behavior, compare base/size/read/write pointer masks across normal, RBC, output, audio, and numbered rings.

### Chunk 3: `chunk-9cccc3320739-00003-of-00003`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_3_0_0_sh_mask.h`

This chunk is a generated-style AMD VCN 3.0.0 register bitfield mask/shift header. It defines preprocessor constants for UVD/VCN memory-check interrupt registers and interrupt-helper semaphore control fields. There is no executable logic here; the file supplies ABI-relevant hardware register layout constants used by DRM/AMDGPU code when programming or decoding VCN registers.

Important symbols are grouped by register comments:

- `UVD_MEMCHECK_SYS_INT_ACK__*`: acknowledge bits for low/high memory-check errors across blocks such as `RE`, `IT`, `MP`, `DB`, `DBW`, `CM`, `MIF_REF`, `VCPU`, `MIF_DBW`, `MIF_CM_COLOC`, `MIF_BSP0`, `MIF_BSP1`, `SRE`, and `IT_RD`.
- `UVD_MEMCHECK_VCPU_INT_EN__*`: enable bits for VCPU-visible memory-check error interrupts, including additional read-path blocks like `CM_RD`, `DB_RD`, `MIF_RD`, `IDCT_RD`, `MPC_RD`, `LBSI_RD`, `RBC_RD`, `MIF_BSP2`, `MIF_BSP3`, `MIF_SCLR`, `MIF_SCLR2`, and `PREF`.
- `UVD_MEMCHECK_VCPU_INT_STAT__*` / `ACK__*`: status and acknowledge masks for VCPU interrupt reporting.
- `UVD_MEMCHECK2_SYS_INT_STAT__*` / `ACK__*`: second memory-check status/ack register set for read-path and scaler/prefetch-related errors.
- `UVD_MEMCHECK2_VCPU_INT_STAT__*` / `ACK__*`: VCPU-facing version of the second memory-check register set.
- `UVD_IH_SEM_CTRL__*`: interrupt-handler/semaphore control fields, including stall enables, clean status bits, `IH_VMID`, `IH_USER_DATA`, and `IH_RINGID`.

Each field has both a `__SHIFT` constant and a corresponding `_MASK`. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which is typical for AMD register headers and supports read-modify-write helpers elsewhere in the driver.

Dependencies are implicit: consumers need the matching address/header definitions for the actual register offsets, likely from companion VCN 3.0.0 register headers. This file itself only provides bit positions and masks and depends only on the C preprocessor.

Integration role: these constants let driver code enable, inspect, and acknowledge VCN memory-check interrupts without hardcoding bit positions. Because these values describe hardware ABI, correctness matters more than style; even a one-bit mismatch can cause missed interrupts, incorrectly acknowledged faults, or writes to reserved fields.

Risks and study notes:

- This is partial file context; earlier register definitions and include guards are not visible except the final `#endif`.
- Several related SYS and VCPU registers share similar field names but differ in bit positions, especially `UVD_MEMCHECK2_SYS_*` versus `UVD_MEMCHECK2_VCPU_*` for `MIF_BSP2`, `MIF_BSP3`, scaler, and prefetch fields. Callers must not substitute masks across register families.
- High-bit masks use `L` suffix values such as `0x80000000L`; code should use unsigned/register-width-safe types when combining or shifting these values.
- Gaps in bit allocation are intentional hardware layout details, for example missing bits between `LBSI_RD` and `RBC_RD` in some registers. Avoid compacting or regenerating these manually without the hardware source data.
