# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Chunk count: 4

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h/chunk-84aff221ec43-00001-of-00004_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h/chunk-84aff221ec43-00002-of-00004_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h/chunk-84aff221ec43-00003-of-00004_research.md` |
| 4 | 786432-887590 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h/chunk-84aff221ec43-00004-of-00004_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-84aff221ec43-00001-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

**Purpose:** Partial view of an AMD VCN 5.3.0 register bitfield header. It defines C preprocessor macros for register field shifts and masks, used by driver code to compose, extract, and test hardware register values for the VCN/UVD video block.

**Important symbols/configuration:** The file is entirely macro definitions under `_vcn_5_3_0_SH_MASK_HEADER`. Visible address blocks include `uvdctxind`, `lmi_adp_indirect`, `uvd_uvd_pg_dec`, and `uvd_uvddec`. Key register groups include clock/power gating (`UVD_CGC_*`, `*_SUVD_CGC_GATE`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`), memory low/deep/shutdown controls (`UVD_CGC_MEM_*`), interrupt/error reporting and acknowledgement (`UVD_MEMCHECK*_SYS/VCPU_INT_*`), scratch registers, ring-buffer controls (`VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, `UVD_RB_*`), firmware/version/features (`UVD_FW_VERSION`, `UVD_VERSION`, `VCN_FEATURES`), register filtering/security violation reporting, page-fault status, and DPG/LMA access controls.

**Dependencies:** This header has no includes and no executable code. It depends on consumers knowing the matching register address definitions from companion ASIC register headers. The macros use a consistent naming convention: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.

**Integration role:** Driver code can use these constants with AMDGPU register helpers to safely set or inspect specific hardware fields without hard-coding bit positions. It is ABI/binary-tooling relevant because the values encode the hardware interface; changing a mask or shift changes actual MMIO programming behavior.

**Risks:** Incorrect masks/shifts can silently corrupt register programming, especially for power gating, clock gating, interrupts, ring pointers, security filters, and page-fault handling. Several register families have repeated layouts with subtle differences, for example `SYS` vs `VCPU` memcheck fields and `MEMCHECK2` bit positions; copy/paste assumptions are risky. The chunk ends mid-definition at `SMP_SUVD_CGC...`, so the file is incomplete here and no conclusion should be drawn about the full header footer or later registers.

**Study notes:** Treat this as generated hardware metadata, not hand-written logic. Study it by grouping macros by register prefix and address block. For implementation work, always pair a `_MASK` with its matching `_SHIFT`; do not reuse a similar-looking field from another register unless the names match exactly.

### Chunk 2: `chunk-84aff221ec43-00002-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

This chunk is a generated-style AMD VCN 5.3.0 register bitfield header. It defines `#define` constants for register field shifts and masks used by DRM/AMDGPU code when programming or decoding VCN/UVD hardware registers. There is no executable logic here; the file is an ABI-facing hardware description layer for MMIO register access.

Important visible symbol groups:

- `*_SUVD_CGC_GATE` and `*_SUVD_CGC_GATE2`: clock-gating gate bit definitions for SUVD sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, codec-specific blocks (`H264`, `HEVC`, `VP9`, `AV1`), `FBC_*`, `MPBE*`, `CDEFE`, `SMPN_*`, and `MPCMIF`.
- `*_SUVD_CGC_CTRL`: clock-gating control mode bit definitions for the same families of VCN/SUVD sub-blocks. Many register variants share the same bit layout, e.g. `AVM_`, `DBR_`, `EFC_`, `ENT_`, `IME_`, `PPU_`, `SAOE_`, `SCM_`, `SDB_`, `SIT*_NXT_`, `SMPA_`, `SMP_`, `SRE_`, and `UVD_`.
- `UVD_CGC_CTRL3`: additional clock-gating control fields, including `CGC_CLK_OFF_DELAY`, `LCM*_MODE`, `MIF_MODE`, `VREG_MODE`, `PE_MODE`, `PPU_MODE`, `SMPATN_MODE`, `DRM_MODE`, and `VIDEO_ATOMIC_MODE`.
- `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`: firmware/driver command and message data registers with full-width data masks or small control fields.
- `UVD_VCPU_INT_*`, `UVD_SYS_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`: interrupt enable/status/ack bit layouts. These expose separate fields for ring-buffer interrupts, semaphore faults, page faults, MIF/MPRD errors, AVM interrupts, firmware request/ack, SUVD function/error interrupts, and encoder buffer-manager interrupts.
- Ring buffer and context definitions: `UVD_RB_BASE_LO*`, `UVD_RB_BASE_HI*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CONTEXT_ID*`.
- Miscellaneous datapath/status registers: `UVD_STATUS`, `UVD_JOB_DONE`, `UVD_RB_ARB_CTRL`, `UVD_MPEG2_*`, `UVD_MPRD_INITIAL_XY`, `UVD_CLK_SWT_HANDSHAKE`, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.

Dependencies and integration role are implicit C preprocessor use: downstream driver code includes this header and uses the `__SHIFT` and `MASK` constants to construct register values, extract fields from reads, acknowledge interrupts, configure clock gating, and set ring-buffer addresses/sizes. The constants pair each named field with its bit position and mask; callers must still apply shifts and masks correctly.

Risks:

- This chunk begins mid-definition (`_GATE__SCLR_MASK`), so the first visible line is incomplete relative to the full file.
- The file is highly repetitive, which makes copy/paste or generation errors hard to spot manually. A wrong mask or shift would silently program the wrong hardware bit.
- Several masks cover multi-bit fields, not single-bit flags, e.g. `UVD_SUVD_INT_*__*_FUNC_INT*_MASK`, `UVD_STATUS__VCPU_REPORT_MASK`, `UVD_MASTINT_EN__INT_OVERRUN_MASK`, `UVD_RB_SIZE__RB_SIZE_MASK`; callers must not treat all masks as booleans.
- Address-related fields such as `UVD_RB_BASE_LO*__SHIFT 0x6` and mask `0xFFFFFFC0L` imply alignment requirements. Misaligned ring-buffer programming would lose low bits.
- Interrupt enable/status/ack registers have similar names but distinct semantics; writing a status mask where an ack mask is required, or enabling an interrupt without handling/acking it, could cause stuck or noisy interrupts.
- High-bit masks use `L` constants such as `0x80000000L`; code using signed intermediates should avoid sign-extension assumptions and prefer unsigned register types.

Study notes:

- Read each register block as `REGISTER__FIELD__SHIFT` plus `REGISTER__FIELD_MASK`.
- Repeated `*_SUVD_CGC_CTRL` layouts suggest a common hardware template across VCN submodules.
- Interrupt groups follow a clear pattern: `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` usually mirror field positions.
- Ring-buffer base low registers mask off lower 6 bits, while size registers mask bits `4..22`; these are useful clues for buffer alignment and size encoding.
- This header is not a place for behavior changes unless matching hardware documentation or generated register tables are being updated.

### Chunk 3: `chunk-84aff221ec43-00003-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

This chunk is a generated AMD VCN 5.3.0 register bitfield header. It defines `_SHIFT` and `_MASK` constants for manipulating hardware MMIO register fields used by the AMDGPU DRM driver, especially UVD/VCN video decode, encode, JPEG decode, memory interface, clock gating, reset, interrupt, and command-ring blocks.

Important symbol groups visible here:

- `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`: firmware power-state, control, reset, scheduler reset, and WIG/AVM reset/clock-force fields.
- `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, `UVD_SUVD_CGC_STATUS`: clock-gating status bits for system, decode, encode, MMSCH, AV1/VP9/HEVC/H.264 subblocks, and all-encode/all-decode activity.
- `CDEFE_SUVD_CGC_GATE`, `CDEFE_SUVD_CGC_GATE2`, `CDEFE_SUVD_CGC_CTRL`: SUVD/CDEFE clock-gate enable and mode fields, including AV1, FBC, MPBE, AVM, SIT/SMP/MPC blocks.
- `UVD_VCPU_*`: VCPU cache/non-cache offsets and sizes, VCPU control, trace, indirect index/data access, runstall/reset/debug/JTAG fields.
- `UVD_LMI_*`: extensive local-memory-interface address BAR fields, VMID selection, urgent/QoS/stall controls, coherency, CRC, latency/perfmon counters, swap controls, prefetch, memory credits, and clean-status bits.
- `UVD_JRBC0/1/2/3_*`: repeated JPEG ring-buffer controller definitions for ring write/read pointers, IB size, ring control, timeout timers, status/interrupt bits, preemption command/fence data, buffer status, and scratch registers.
- `UVD_JPEG_*`, `JPEG_DEC_*`: JPEG decode control, ring base/pointers/size, SPS image dimensions and chroma format, decode/tier controls, interrupt enable/status, output buffer pointers, pitch, tiling/surface address configuration for GFX8/GFX10, output XY, GP command/data, and soft reset.
- `UVD_JMI_*`, `JPEG_MEMCHECK_*`: JPEG memory interface controls, urgent/latency/perfmon state, memory clamping/safe address registers, clean status, interrupt enable/status/ack, and read/write high/low memory-check error reporting.

Dependencies are purely preprocessor-level: consumers include this header and combine these constants with register-address headers and AMDGPU register read/write helpers. The constants assume 32-bit register values; most masks use `L` suffix and cover either single-bit flags, packed small fields, or full `0xFFFFFFFFL` data/address halves.

Integration role: this file is part of the ASIC register-description layer. Runtime driver code can write fields by shifting values according to `__SHIFT` and masking with `__MASK`, or test status bits after MMIO reads. The address-block comments show the hardware register namespaces this chunk covers, including decoder, JPEG, JMI, LMI, JRBC, and common interrupt/memcheck blocks.

Risks and caveats:

- This is hardware-contract data, not logic. A wrong mask or shift can cause invalid MMIO programming, broken video/JPEG engines, hangs, bad power/reset sequencing, or memory access faults.
- Many register families are repeated with near-identical layouts across JRBC instances; copy/paste edits are high risk.
- Full-width masks and split 64-bit BAR low/high fields require callers to handle address splitting, alignment, VMID, and endian/swap settings correctly.
- Interrupt/status/ack registers use matching bit layouts; callers must know whether bits are write-one-to-clear or normal write fields from external hardware docs or driver usage, not from this chunk alone.
- The chunk starts and ends mid-file, so header guards, includes, surrounding register groups, and final definitions are not visible.

Study notes: treat this header as generated ABI-like hardware metadata. Read it alongside the corresponding register-address header and the VCN/JPEG driver implementation that uses these names. The most useful way to study it is by grouping fields by subsystem: reset/power, clock gating, VCPU setup, LMI memory routing, JRBC command rings, JPEG decode path, and interrupt/memcheck handling.

### Chunk 4: `chunk-84aff221ec43-00004-of-00004`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`

This chunk is the tail of an AMDGPU VCN 5.3.0 register shift/mask header. It contains C preprocessor constants for hardware bitfields, not executable logic. The visible portion covers JPEG interrupt/control bits, JPEG clock-gating and performance counters, VCN UMSCH scheduler controls, MES micro-engine control/status/register windows, hypervisor/base-address fields, and MMSCH/LMI address and status fields.

Important symbols are all `#define` pairs following the pattern `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`. Driver code can use these to construct or decode 32-bit MMIO register values. Examples include `JPEG_IH_CTRL__IH_VMID_MASK`, `JPEG_CGC_CTRL__DYN_CLOCK_MODE_MASK`, `VCN_UMSCH_MASTINT_EN__SYS_EN_MASK`, `VCN_MES_CNTL__MES_HALT_MASK`, `VCN_MES_IC_BASE_CNTL__EXE_DISABLE_MASK`, and `UVD_LMI_MMSCH_CTRL__MMSCH_VM_MASK`. Many fields are full-register data windows with `0xFFFFFFFFL` masks, while address fields often encode alignment by starting at bit 6, 12, or 16.

The chunk is organized by generated `addressBlock` comments: `uvd_uvd_jpeg_common_sclk_dec`, `uvd_vcn_umsch_dec`, `uvd_vcn_cprs64dec`, `uvd_vcn_hypdec`, and `uvd_slmi_adpdec`. These blocks indicate hardware integration domains: JPEG clock/perf control, UMSCH scheduling and mailbox/interrupt handling, MES program/debug/control state, instruction/data aperture setup, and MMSCH/LMI BAR/VMID/coherency/status configuration.

Dependencies are implicit. This header is intended to be included by AMD DRM/AMDGPU VCN implementation files alongside address-definition headers and register access helpers. It does not include other files in the visible chunk and has no functions, structs, or runtime dependencies. Its integration role is ABI-like hardware documentation for kernel code: changing a mask or shift changes how the driver programs GPU registers.

Risks are primarily correctness risks. A wrong bit mask can enable the wrong interrupt, corrupt ring buffer pointer programming, misconfigure VMID/cache policy, or break MES reset/halt/cache invalidation paths. Naming inconsistencies should be treated cautiously: `VCN_MES_DC_OP_CNTL` contains both `DEPRECATED` and misspelled `DEPRACATED` fields, and some ring fields such as `VCN_UMSCH_RB_SIZE__WPTR`/`RB_RPTR__WPTR` may reflect generated naming rather than semantic clarity. Do not “fix” these names without checking the generator or hardware source.

Study notes: read this file as generated register metadata. The useful mental model is `value = (field << SHIFT) & MASK`, or `field = (reg & MASK) >> SHIFT`. Pay attention to alignment-bearing masks such as `VCN_UMSCH_RB_BASE_LO__RB_BASE_LO_MASK 0xFFFFFFC0L`, `VCN_MES_IC_BASE_LO__IC_BASE_LO_MASK 0xFFFFF000L`, and `VCN_MES_DC_BASE_LO__DC_BASE_LO_MASK 0xFFFF0000L`; these imply low address bits are not directly programmable. The final `#endif` closes the header guard whose opening is outside this chunk.
