# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`
Chunk count: 5

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h/chunk-04cce38e3efa-00001-of-00005_research.md` |
| 2 | 262144-524288 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h/chunk-04cce38e3efa-00002-of-00005_research.md` |
| 3 | 524288-786432 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h/chunk-04cce38e3efa-00003-of-00005_research.md` |
| 4 | 786432-1048576 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h/chunk-04cce38e3efa-00004-of-00005_research.md` |
| 5 | 1048576-1178761 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h/chunk-04cce38e3efa-00005-of-00005_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-04cce38e3efa-00001-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

**Purpose**  
Partial auto-generated-style register-definition header for AMD VCN 4.0.3/UVD hardware. It encodes MMIO register field layouts as `__SHIFT` and `__MASK` macros so driver code can pack/unpack bitfields without hardcoding literals.

**Important symbols / configuration**
- Include guard: `_vcn_4_0_3_SH_MASK_HEADER`.
- Address block annotation: `aid_uvd0_uvddec`, indicating this chunk is for a specific UVD/VCN decode register block.
- Core top-level register fields:
  - `UVD_TOP_CTRL__STANDARD__SHIFT/MASK`
  - `UVD_TOP_CTRL__STD_VERSION__SHIFT/MASK`
- Clock-gating control families:
  - `UVD_CGC_GATE` and `UVD_CGC_CTRL` define coarse clock-gate enables/modes for units like `SYS`, `UDEC`, `MPEG2`, `RBC`, `VCPU`, `MMSCH`, `PPU`.
  - Large repeated `*_SUVD_CGC_GATE`, `*_SUVD_CGC_GATE2`, and `*_SUVD_CGC_CTRL` families define finer-grained gating for subblocks such as `AVM`, `CDEFE`, `DBR`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT`, `SMP`, `SMPA`, `SRE`, `UVD_MPBE0`, `UVD_MPBE1`, `UVD`.
- Codec/feature-specific bits visible in the masks:
  - `H264`, `HEVC`, `VP9`, `AV1`
  - `FBC_PCLK`, `FBC_CCLK`
  - `MPBE0`, `MPBE1`, `MPC1`
  - `SIT_NXT_CMN`, `SIT_NXT_DEC`, `SIT_NXT_ENC`
- Pattern is consistent: each field has a bit-position macro and a literal mask macro, with no helper functions.

**Dependencies**  
This header is self-contained in the visible chunk and includes no other headers. Its practical dependency is external driver code that knows register addresses and uses these bitfield constants when programming MMIO registers. The naming strongly implies pairing with companion register-offset headers, but those are not visible here.

**Integration role**  
This file sits at the hardware-definition layer of the AMD DRM driver stack. It is ABI/binary-tooling-relevant because these constants must exactly match the silicon register spec; higher-level power-management, decode/encode, and bring-up code will rely on these values to enable/disable clocks and configure block behavior safely.

**Risks**
- Extremely high duplication across `*_SUVD_CGC_GATE`, `*_GATE2`, and `*_CTRL` families makes silent copy/paste/spec-sync errors plausible.
- Bit definitions are hardware-contract data; any wrong mask/shift causes incorrect register writes with little type safety.
- The chunk is truncated mid-definition at `SCM_SUVD_CGC_CTRL__SRE_MODE__SHIFT`, so this is not a complete view of the header.
- Literal suffixes use `L`; consumers must still ensure register access code uses widths/types appropriate for the target platform.

**Study notes**
- Treat this as declarative spec data, not logic.
- Learn the hierarchy by grouping macros into:
  - coarse UVD top/CGC registers,
  - per-subblock `GATE`,
  - extended `GATE2`,
  - per-subblock `CTRL`.
- The repeated field names across subblocks suggest a templated hardware layout: once one block is understood, the rest mostly differ by register identity rather than field semantics.
- If tracing runtime behavior, look for code that combines companion register addresses with these `SHIFT/MASK` pairs using register-field helper macros.

### Chunk 2: `chunk-04cce38e3efa-00002-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

**Purpose:** Partial view of an AMDGPU VCN 4.0.3 ASIC register shift/mask header. It defines C preprocessor constants for hardware register bitfields: each field generally has `__SHIFT` and `__MASK` macros used to encode, decode, set, clear, or test register values.

**Important symbols/configuration:**
- Large repeated `*_SUVD_CGC_CTRL` blocks define clock-gating control bits for SUVD sub-blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, `SCLR`, `UVD_SC`, `ENT`, `IME`, `SITE`, `EFC`, `SAOE`, `SMPA`, `MPBE*`, AV1, next-gen SIT, FBC clocks, and `CDEFE`.
- Interrupt groups include `UVD_VCPU_INT_EN/STATUS/ACK`, `UVD_SYS_INT_EN/STATUS/ACK`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, and secondary `*2` interrupt registers.
- Command/mailbox interfaces include `UVD_GPCOM_*`, `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_IOV_MAILBOX`, and response/context IDs.
- Ring-buffer and command submission fields include `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_RBC_RB_CNTL`, `UVD_RBC_*`, `UVD_JOB_START`, and `UVD_JOB_DONE`.
- Reset and power/status fields include `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_STATUS`, `UVD_FW_POWER_STATUS`, and several `*_CGC_STATUS` registers.
- Address/memory-interface blocks define many low/high 64-bit BAR register halves for LMI clients, plus VCPU cache/noncache offsets and sizes.
- MPC decode-related registers include swap control, performance counters, pitch, mux/ALU selection, and indirect index/data access.

**Dependencies:** This chunk has no includes, types, functions, or runtime logic. It depends only on the C preprocessor. In practice, these macros are ABI-level companions to register address definitions and AMDGPU register access helpers, but the corresponding address header and call sites are not visible in this chunk.

**Integration role:** The file is a hardware contract layer. Driver code can combine an address macro from another header with these masks/shifts to perform register programming for VCN firmware control, video ring buffers, interrupt routing/acknowledgment, clock gating, reset sequencing, memory BAR setup, and decode/encode status handling.

**Risks:**
- This chunk starts and ends mid-file, so the first and last macro groups are incomplete.
- Many registers have similar names but not identical layouts; for example enable/status/ack fields and secondary interrupt registers should not be mechanically assumed equivalent.
- High-bit masks such as `0x80000000L` use `L`; consumers should avoid signedness surprises when composing values.
- Alignment-sensitive fields are encoded through masks such as `0xFFFFFFC0L` and shifts like `0x6`; writing raw addresses without respecting masked low bits would corrupt register programming.
- Reserved/gap bits are visible in several layouts; callers must preserve unrelated bits during read-modify-write sequences.

**Study notes:** Treat this as generated or specification-derived register metadata. The useful reading pattern is to group macros by comment header, then map each register to its operational area: CGC clock gating, interrupt handling, ring buffers, reset/status, VCPU firmware memory, MPC decode, RBC command processing, or LMI memory windows. Do not simplify repeated blocks unless verified against the full hardware spec or generated source.

### Chunk 3: `chunk-04cce38e3efa-00003-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

This chunk is a generated-style AMDGPU ASIC register bitfield header for VCN 4.0.3, defining `#define` constants for register field shifts and masks. It contains no executable logic, types, includes, or functions; its role is to let driver code compose, extract, and update MMIO register values using stable symbolic names.

Important visible register groups include LMI/JMI memory interface controls, JPEG decode blocks, JPEG ring-buffer control, ECC/RAS error status, interrupt enable/status/ack registers, memory-check error reporting, clock/power gating, performance counters, and PGFSM power-state fields. Naming follows the AMD convention:

- `REGISTER__FIELD__SHIFT`
- `REGISTER__FIELD_MASK`

Major visible symbols/configuration areas:

- `UVD_LMI_*`: VCPU cache/NC VMIDs, latency counters, SPH/status, coherency, urgent controls, credits, swap controls, prefetch control, BAR low/high address fields, and RAS control.
- `UVD_JPEG_*` / `JPEG_DEC_*`: JPEG decode command/control, ring base/read/write pointers, SPS metadata, interrupt bits, tier controls, output buffers, pitches, tiling/address configuration for GFX8/GFX10, soft reset.
- `VCN_*_ERR_STATUS_*`: repeated CE/UE ECC/parity/error status layouts for video/JPEG memory blocks, with validity flags, address/memory id fields, counts, poison/reserved bits, and `Err_clr`.
- `UVD_JRBC0_*`: JPEG ring-buffer command processor fields for RB/IB pointers, size, timers, urgent control, status, preemption, fence data, and scratch.
- `UVD_JMI0_*` / `UVD_JMI_*`: JPEG memory-interface arbitration, VMIDs, 64-bit BAR pairs, swap control, atomic write control, urgent/QoS, latency/perf counters, clean status, and reset.
- `JPEG_SYS_INT_*`, `JPEG_MEMCHECK_SYS_INT_*`: system interrupt enable/status/ack masks for up to eight decode JPEG cores, JRBC instances, page-fault reports, RAS control, and memory-check high/low read/write violations.
- `JPEG_CGC_*`: clock-gating control/status and memory light/deep/shutdown sleep controls for JPEG decode/encode/common blocks.
- `UVD_PGFSM_CONFIG` / `UVD_PGFSM_STATUS`: visible start of power-gating FSM configuration/status fields for multiple UVD subdomains.

Dependencies are implicit: this header is meant to be included by AMDGPU VCN/JPEG driver code alongside matching register-address headers. The macros depend on C preprocessor use and integer bit operations; values use `L` suffixes and assume 32-bit register fields unless split into low/high 64-bit BAR registers.

Integration role: this file is part of the hardware ABI surface between the kernel driver and AMD VCN/JPEG blocks. Driver code likely uses these masks with register read/modify/write helpers to configure memory VMIDs, address swizzling, interrupts, reset sequencing, clock/power gating, RAS reporting, and JPEG command rings. Correctness here is hardware-critical because these constants describe bit positions, not software policy.

Risks visible in this chunk:

- The chunk begins mid-line (`3_VMID_MASK ...`) and ends truncated (`#de`), so this is only a partial view and cannot be treated as a complete valid header.
- Manual edits would be risky; a one-bit mask or shift error can corrupt MMIO programming, break decode, misroute VMIDs, mask interrupts, or mis-handle ECC/RAS status.
- Many repeated per-core fields are easy to confuse, especially `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK`, which share layouts but have different semantics.
- Low/high 64-bit BAR fields must be programmed consistently; using only one half or mixing read/write/preempt/JRBC/JPEG BAR symbols would misdirect DMA.
- Some fields are status or acknowledge/clear bits (`Err_clr`, `INT_ACK`, reset status); treating them as persistent configuration could cause lost diagnostics or stuck reset/interrupt behavior.

Study notes: read this file as a register map, not as normal C logic. Group macros by address block comments first, then by register name. For any driver use, verify both the register address header and this mask header together: this file says which bits mean what, but not where the register lives or when it is safe to write.

### Chunk 4: `chunk-04cce38e3efa-00004-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

This chunk is a generated-style AMD VCN 4.0.3 register bitfield header. It defines `#define` constants for register field shifts and masks, used by driver code to compose, extract, and test MMIO register values for the VCN/UVD video engine, JPEG rings, MMSCH scheduler, LMI memory interfaces, GPU IOV, power management, RAS, and ring-buffer control paths.

Important symbol patterns:

- Every register block is represented as comments plus `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`.
- Masks are 32-bit constants with `L` suffix, often full-width (`0xFFFFFFFFL`) for data/address low/high registers.
- Address blocks visible here include `aid_uvd0_mmsch_dec`, `aid_uvd0_slmi_adpdec`, repeated `aid_uvd0_uvd_jrbcN_uvd_jrbc_dec`, and repeated `aid_uvd0_uvd_jmiN_uvd_jmi_dec`.
- The chunk begins mid-token: `fine UVD_PGFSM_STATUS...`, indicating the provided view starts inside a preceding `#define`.

Major functional areas:

- Power and gating: `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_PGFSM_STATUS`, `UVD_DPG_PAUSE`, `UVD_VCLK_DS_CNTL`, `UVD_DCLK_DS_CNTL`.
- Feature/version discovery: `VCN_FEATURES`, `UVD_VERSION`, `UVD_FW_VERSION`.
- Ring buffers and doorbells: `VCN_RB_DB_CTRL*`, `VCN_JPEG_DB_CTRL*`, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, `UVD_RB_*`, `UVD_OUT_RB_*`, `UVD_AUDIO_RB_*`, `UVD_RBC_RB_*`.
- MMSCH scheduler: `MMSCH_UCODE_*`, `MMSCH_SRAM_*`, `MMSCH_CTL`, `MMSCH_CNTL`, interrupts, VM busy/status, VF mailbox, scratch, GPU IOV command/status blocks.
- Virtualization/IOV: `UVD_GPUIOV_STATUS`, `MMSCH_GPUIOV_*`, VF context/GPCOM address/size/VMID/mailbox registers.
- RAS/error handling: `UVD_RAS_*`, `VCN_RAS_CNTL_MMSCH`, `CC_UVD_VCPU_ERR*`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_PF_STATUS`.
- JPEG command engines: repeated `UVD_JRBC1` through `UVD_JRBC7` register masks for write/read pointers, IB size, conditional-read timers, soft reset, status, preempt commands, fence data, and scratch.
- JPEG memory interface instances: repeated `UVD_JMI1` through partial `UVD_JMI5`, covering JPEG page-fault control, JRBC/JPEG LMI controls, VMIDs, 64-bit BAR low/high pairs, swap control, atomic control, and drop bits.

Dependencies and integration role:

- This header has no functions or runtime logic; it is a compile-time register layout dependency for AMDGPU kernel driver code.
- It is likely paired with an offset header for the same IP version; this file supplies field layout while other headers supply register addresses.
- Driver code typically uses these masks/shifts with MMIO helpers to write fields without hard-coding bit positions.

Risks:

- Values are hardware ABI: changing a shift or mask can silently break register programming.
- Repeated instance blocks (`JRBC1`-`JRBC7`, `JMI1`-`JMI5`) are easy to miscopy; names differ only by index.
- Some identifiers contain apparent typos preserved from hardware specs, e.g. `FUNCTINO_ID`; consumers must use the exact macro names.
- Multi-register 64-bit addresses are split into low/high fields; programming order and alignment are external concerns not visible here.
- The chunk boundary truncates the first and last visible lines, so this view should not be treated as a complete header.

Study notes:

- Read macro names structurally: `REGISTER__FIELD__SHIFT` gives the right shift count, and `REGISTER__FIELD_MASK` gives the already-positioned mask.
- Ring pointer fields commonly start at bit 4 with mask `0x007FFFF0L`, implying low bits are not part of the pointer field.
- Many BAR/address low/high fields are full-width, while VMID fields are usually 4-bit nibbles.
- Status/control pairs often share adjacent bits, for example status/ack, enable/hit, request/ack, or occurred/clear fields.
- Treat this file as generated register metadata rather than hand-authored logic; correctness comes from matching the hardware register specification.

### Chunk 5: `chunk-04cce38e3efa-00005-of-00005`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_4_0_3_sh_mask.h`

Partial header chunk defining AMD VCN 4.0.3 register field shifts and masks. This section is pure preprocessor metadata: no functions, types, storage, or executable logic. It is intended to pair with register address headers so driver code can construct, extract, and update bitfields for UVD/VCN JPEG, JRBC, LMI, JMI, clock-gating, scratch, interrupt, CRC, and memcheck registers.

Important symbol families visible here:

- `UVD_JMI5_*`, `UVD_JMI6_*`, `UVD_JMI7_*`: repeated per-JMI decode blocks for JPEG/JRBC memory interface controls.
- `*_JPEG_DEC_PF_CTRL`: prefetch handling disable and software gating bits.
- `*_UVD_LMI_JRBC_CTRL`, `*_UVD_LMI_JPEG_CTRL`: arbitration wait enables, max burst fields, read/write swap fields.
- `*_JPEG_LMI_DROP`: drop controls for JPEG/JRBC read/write/atomic paths.
- `*_VMID`: VMID selectors for IB, RB, JPEG, preempt, and atomic write paths.
- `*_64BIT_BAR_LOW/HIGH`: low/high halves of 64-bit base-address-style registers, each exposing full 32-bit payload masks.
- `*_UVD_JMI_DEC_SWAP_CNTL`, `*_UVD_JMI_ATOMIC_CNTL`, `*_ATOMIC_CNTL2`: byte/lane swap and atomic path control fields.
- `UVD_CGC_MEM_CTRL`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, `UVD_CGC_CTRL2`: memory light-sleep/deep-sleep/shutdown and dynamic clock ramp controls.
- `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`: full-width software scratch registers.
- `UVD_IH_SEM_CTRL`: interrupt/semaphore stall, clean status, VMID, user data, and ring ID fields.
- `UVD_LMI_CRC*`: full-width CRC32 fields.
- `UVD_MEMCHECK_*`: interrupt enable/status/ack masks for system and VCPU memory-check error reporting, split across first and second status/ack register sets.

Dependencies are implicit C preprocessor usage only. Consumers must include this header from AMDGPU/DRM register programming code and combine these macros with register address definitions from adjacent generated ASIC headers. The naming convention encodes `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK`, which lets call sites use common AMDGPU bitfield helpers or manual mask/shift operations.

Integration role is hardware ABI-adjacent: these constants describe the exact MMIO register layout expected by VCN 4.0.3 hardware. Correctness matters for power management, memory-interface setup, address programming, preemption fences, JPEG decode paths, interrupt handling, and error acknowledgement. The repeated JMI5/JMI6/JMI7 blocks suggest multiple similar decode/JMI instances with identical field layouts in this visible range.

Risks and gotchas:

- This is generated-style register metadata; hand edits are high risk because a one-bit shift or mask error can silently misprogram hardware.
- Many fields are full-width `0xFFFFFFFFL`; consumers must still preserve 64-bit low/high ordering and avoid truncation when composing addresses.
- `L` suffix type width can vary by platform ABI, though Linux kernel builds typically handle these constants in unsigned register-width contexts. Call sites should avoid signed interpretation.
- Error enable/status/ack layouts differ between `SYS`, `VCPU`, `MEMCHECK2_SYS`, and `MEMCHECK2_VCPU`; similar names do not guarantee identical bit positions.
- This chunk begins mid-file, with an apparent truncated first line before `UVD_JMI5_UVD_JPEG_DEC_PF_CTRL__DEC_PF_SW_GATING_MASK`; the complete surrounding header guard and earlier definitions are not visible here.

Study notes: read these macros as a hardware register map, not as application logic. The useful pattern is identifying a register block, then matching each field’s `SHIFT` and `MASK`. For driver archaeology, search call sites for the register basename, for example `UVD_JMI6_UVD_JMI_ATOMIC_CNTL` or `UVD_CGC_MEM_CTRL`, then verify that writes preserve unrelated bits and use the matching instance prefix.
