# Chunk Research: chunk_b85ad9ce45d4_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 2379-4710

## Scope

This chunk is a generated AMD VCN 5.3.0 register shift/mask header slice. It contains no executable C functions, structs, enums, or mutable objects. Its public API is a large set of preprocessor constants named `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`, used by AMDGPU code to compose, update, decode, or poll VCN/UVD hardware registers.

The chunk starts in the middle of the `SMP_SUVD_CGC_GATE` mask list, then covers complete `SRE_SUVD_CGC_GATE` and `UVD_SUVD_CGC_GATE` groups. It ends after `UVD_ENC_PIPE_BUSY` and immediately before the next `UVD_FW_POWER_STATUS` group.

## APIs And Register Groups

The visible API surface is register-field constants for these broad areas:

- SUVD clock-gating gate registers: tail of `SMP_SUVD_CGC_GATE`, plus `SRE_SUVD_CGC_GATE` and `UVD_SUVD_CGC_GATE`. These expose gate bits for blocks such as `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264/HEVC/VP9/AV1 subblocks, `FBC_PCLK`, `FBC_CCLK`, and `SMPA`.
- Secondary SUVD clock-gating gate registers: `AVM`, `DBR`, `ENT`, `IME`, `SAOE`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, and `UVD` variants of `*_SUVD_CGC_GATE2`. These all share fields for `MPBE0`, `MPBE1`, `SIT_AV1`, `SDB_AV1`, `MPC1`, `SRE_AV1_ENC`, `CDEFE`, `AVM_0`, `AVM_1`, `SIT_NXT_*`, `SMPN_*`, and `MPCMIF`.
- SUVD clock-gating control registers: `AVM`, `DBR`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, `SMP`, `SRE`, and `UVD` variants of `*_SUVD_CGC_CTRL`. These define `*_MODE` bits for legacy and newer subblocks, plus `FBC_PCLK`, `FBC_CCLK`, and `CDEFE_MODE`.
- Global clock-gating control: `UVD_CGC_CTRL3` exposes a clock-off delay field and mode bits for `LCM0`, `LCM1`, `MIF`, `VREG`, `PE`, `PPU`, `SMPATN`, `DRM`, and `VIDEO_ATOMIC`.
- GPCOM register fields: `UVD_GPCOM_VCPU_DATA0`, `UVD_GPCOM_VCPU_DATA1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0`, and `UVD_GPCOM_SYS_DATA1`. The data registers are full 32-bit payloads; the SYS command register includes `CMD_SEND`, command payload bits, and `CMD_SOURCE`.
- VCPU, SUVD, encoder, master, and system interrupt registers: enable/status/ack groups for `UVD_VCPU_INT_*`, `UVD_SUVD_INT_*`, `UVD_ENC_VCPU_INT_*`, `UVD_MASTINT_EN`, and `UVD_SYS_INT_*`.
- Job/context/ring-buffer registers: `UVD_JOB_DONE`, `UVD_CBUF_ID`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_NO_OP`, ring base/size groups for RB 1-4, output RB, and audio RB, plus `UVD_RB_ARB_CTRL`.
- IOV and context-window helpers: `UVD_IOV_ACTIVE_FCN_ID`, `UVD_IOV_MAILBOX`, `UVD_IOV_MAILBOX_RESP`, `UVD_CTX_INDEX`, `UVD_CTX_DATA`, `UVD_CXW_WR`, and related interrupt-id/context-id fields.
- Legacy decode setup and scratch registers: MPEG2, pitch/width/height/base placeholder fields, `UVD_MPRD_INITIAL_XY`, `UVD_MPEG2_CTRL`, DXVA buffer sizing, `UVD_SCRATCH_NP`, clock-switch handshake, and `UVD_GP_SCRATCH0` through `UVD_GP_SCRATCH23`.
- Extended status/interrupt registers: `UVD_VCPU_INT_STATUS2`, `UVD_VCPU_INT_ACK2`, `UVD_VCPU_INT_EN2`, `UVD_SUVD_CGC_STATUS2`, and `UVD_SUVD_INT_{STATUS,EN,ACK}2`.
- Status and busy registers: `UVD_STATUS` reports RBC/VCPU/fill/GPCOM/DRM/SYS request state, while `UVD_ENC_PIPE_BUSY` exposes per-pipeline encoder busy bits across IME/SMP/SIT/SDB/ENT/LCM/MDM/MIF/CDEFE/SAOE paths.

## Control Flow

There is no runtime control flow in this chunk. The practical flow is imposed by consumers that include the matching offset header and use these masks with register access helpers such as `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_SOC15_P`, `SOC15_WAIT_ON_RREG`, or packet emission code.

Typical hardware-side sequences implied by the fields are:

- Clock-gating setup reads a CGC gate/control register, sets or clears selected block masks, and writes the value back.
- Interrupt handling enables a bit in an `*_INT_EN` register, reads a parallel `*_INT_STATUS` bit, then writes the corresponding `*_INT_ACK` bit to clear or acknowledge it.
- GPCOM command paths write data words, set a command/send bit, and later observe status or interrupt bits.
- Ring-buffer initialization writes aligned low/high base addresses and size fields for decode, output, and audio rings.
- Status polling checks `UVD_STATUS`, `UVD_SUVD_CGC_STATUS2`, or `UVD_ENC_PIPE_BUSY` bits before power, reset, ring, or workload transitions.

Those behaviors are not implemented here; this file only defines the bit positions and masks for hardware register ABI consumers.

## State And Data Model

This chunk owns no state. It models state as 32-bit hardware register fields:

- Most fields are single-bit flags, with mask values exactly matching `1 << SHIFT`.
- Some fields are packed bit ranges, including interrupt functional lanes such as `SRE_FUNC_INT`, `SIT_FUNC_INT`, `SMP_FUNC_INT`, `SCM_FUNC_INT`, `SDB_FUNC_INT`, `SMPA_FUNC_INT`, and `SDB_AV1_FUNC_INT`.
- Ring base low fields begin at bit 6 and ring size fields begin at bit 4, so consumers must provide values aligned to the hardware requirements represented by those low-bit-zero masks.
- Scratch, context, mailbox, and many legacy decode placeholder fields expose full 32-bit data payloads.
- `UVD_STATUS` contains reserved or filler bit ranges named `FILL_0` and `FILL_1`; those are visible masks but should not be treated as normal driver-owned state without hardware documentation.

## Dependencies

These macros depend on the corresponding VCN 5.3.0 offset definitions, especially `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`, to map register names such as `regUVD_STATUS` or `regUVD_GPCOM_*` to MMIO addresses. The shift/mask header itself includes no files and declares no types.

Known consumers include VCN/JPEG AMDGPU driver code that includes `vcn/vcn_5_3_0_sh_mask.h` alongside the matching offset header. Similar VCN generation headers expose the same macro families, and older/newer VCN implementation files use these names with SOC15 register helpers for clock-gating, power, interrupt, ring, and command handling.

## Risks

- This is generated register ABI data. A wrong shift or mask silently changes hardware programming and is difficult to catch through normal unit testing.
- The repeated CGC gate/control groups are mechanically similar. A copy/generator error in one replicated block could be overlooked during review.
- The chunk begins and ends mid-file. A consumer needs earlier and later groups to understand the full VCN 5.3.0 register surface and the complete header guard context.
- Mask constants do not validate caller intent. Values can be truncated, reserved bits can be written, and alignment requirements for ring bases/sizes are only implied by the masks.
- Some field names are broad or opaque (`DUM`, `FILL_*`, `MPCMIF`, `CDEFE`, `SMPN_*`). Semantic meaning requires the hardware spec or nearby AMDGPU usage; this header only gives bit layout.
- Interrupt enable/status/ack groups are parallel but not perfectly identical. For example status groups include some report bits not present in enable/ack groups, so consumers should not blindly reuse masks across register classes.

## Unresolved Cross-Chunk References

- Lines before 2379 contain the start of `SMP_SUVD_CGC_GATE`; only its final masks are visible in this chunk.
- `UVD_GPCOM_VCPU_CMD` is not visible in this chunk, while `UVD_GPCOM_VCPU_DATA0/1` are. The command register group must be resolved from an earlier line range to document the complete VCPU GPCOM path.
- Power, reset, memory-interface, VCPU control, RBC control, and other VCN/UVD register groups used together with these fields are in other chunks.
- The next group after line 4710 is `UVD_FW_POWER_STATUS`, so firmware power-state bit definitions are outside this report.
- Offset definitions and actual AMDGPU register access call sites are outside this chunk; they determine which of these masks are used for VCN 5.3.0 runtime initialization, interrupt handling, and power management.
