# Chunk Research: chunk_d1358696924f_0002

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_sh_mask.h`
Line range: 2276-4763

## Scope

This chunk is a middle slice of the generated AMD VCN 5.0.0 shift/mask header. It contains C preprocessor constants for hardware register bit fields, using the generated `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` naming pattern.

The range starts inside the `SMP_SUVD_CGC_CTRL` register family, beginning at `SMP_SUVD_CGC_CTRL__EFC_MODE__SHIFT`, and ends immediately after the first shift macro for `UVD_JPEG_DEC_PF_CTRL` in the following `uvd_uvd_jmi0_uvd_jmi_dec` address block. It defines 2,151 macros in this slice: 1,071 shift constants and 1,080 mask constants. There are no functions, structs, enums, conditionals, loops, or executable statements.

## APIs And Data Defined

The exported API surface is the macro set for VCN/JPEG register field extraction and composition. Consumers pair these names with register offsets from `vcn_5_0_0_offset.h` and MMIO helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `SOC15_WAIT_ON_RREG()`, and register dump helpers.

Visible register groups include:

- Boundary carry-in from `uvd_uvddec`: tail fields for `SMP_SUVD_CGC_CTRL`.
- Additional SUVD clock-gating controls: `SRE_SUVD_CGC_CTRL`, `UVD_SUVD_CGC_CTRL`, and `UVD_CGC_CTRL3`.
- VCPU/sys command and data mailbox fields: `UVD_GPCOM_VCPU_DATA0/1`, `UVD_GPCOM_SYS_CMD`, `UVD_GPCOM_SYS_DATA0/1`, and `UVD_GPCOM_VCPU_CMD`.
- Interrupt control and reporting fields for VCPU, SUVD, encoder VCPU, master interrupt, and system interrupt registers: `*_INT_EN`, `*_INT_STATUS`, and `*_INT_ACK` families.
- Firmware/driver handoff and ring state: `UVD_DRV_FW_MSG`, `UVD_FW_DRV_MSG_ACK`, `UVD_JOB_DONE`, `UVD_CONTEXT_ID`, `UVD_CONTEXT_ID2`, `UVD_RB_BASE_*`, `UVD_RB_SIZE*`, `UVD_OUT_RB_*`, `UVD_IOV_*`, `UVD_RB_ARB_CTRL`, context access registers, scratch registers, audio ring base/size, and power/status/control registers.
- Decode datapath and reset/status fields: MPEG2 registers, picture dimensions, pitch, base addresses, clock handshake, `UVD_STATUS`, `UVD_ENC_PIPE_BUSY`, `UVD_FW_POWER_STATUS`, `UVD_CNTL`, `UVD_SOFT_RESET`, `UVD_SOFT_RESET2`, `UVD_MMSCH_SOFT_RESET`, `UVD_WIG_CTRL`, `UVD_CGC_STATUS`, `UVD_CGC_UDEC_STATUS`, and `UVD_SUVD_CGC_STATUS`.
- `uvd_vcn_cdefe_cdefe_broadcast_dec0`: CDEFE SUVD clock-gating gate, gate2, and control fields.
- `uvd_ecpudec`: VCPU cache/noncache offset and size fields, VCPU control, processor ID, trace, and indirect index/data fields.
- `uvd_lmi_adpdec`: many local-memory-interface 64-bit BAR low/high registers for UDEC/LMI clients, VMID controls, latency counters, urgent/control/status/perfmon fields, swap controls, RBC VMIDs, MC credits, ADP indirect access, page-fault enable, and prefetch controls.
- `uvd_uvd_jpeg0_jpegnpdec`: JPEG control, ring buffer base/read/write/size, decode count, SPS info, reset timer, scratch, interrupt enable/status, tier controls, and tier status.
- `uvd_uvd_jpeg_sclk0_jpegnpsclkdec`: JPEG output buffer pointers, pitch/UV pitch, GFX8/GFX10 tiling and address configuration, address mode, output dimensions, JPEG GPCOM command/data, scratch, and JPEG soft reset.
- `uvd_uvd_jrbc0_uvd_jrbc_dec`: JPEG ring-buffer controller write/read pointers, RB control, IB size/update, urgent control, conditional-read timers, soft reset, status/error/trap/interrupt bits, buffer status, preempt command, preempt fence data, RB size, and scratch.
- Boundary carry-out into `uvd_uvd_jmi0_uvd_jmi_dec`: only `UVD_JPEG_DEC_PF_CTRL__DEC_PF_HANDLING_DIS__SHIFT` is visible in this chunk.

## Control Flow

There is no runtime control flow. The only ordering is textual and generated: register comments are grouped by address block, followed by bit shift constants and mask constants for each field.

The indirect consuming flow is:

1. VCN/JPEG driver code includes `vcn_5_0_0_offset.h` and this `vcn_5_0_0_sh_mask.h` header.
2. Driver code reads or prepares a 32-bit register value.
3. It uses the `*_MASK` and `*_SHIFT` macros to test, clear, insert, or wait on specific hardware fields.
4. The resulting value is written to the VCN or JPEG hardware register, or decoded for status/interrupt/reset handling.

## State And Data Effects

This header chunk has no mutable state and performs no reads or writes. Its macros become compile-time constants in consuming C files.

The hardware state affected by consumers includes:

- Clock-gating modes and status for UVD/SUVD/CDEFE subblocks.
- VCN command mailboxes and firmware-driver message acknowledgement.
- Interrupt enable/status/ack bits for VCPU, encoder, SUVD, system, master, and JPEG paths.
- VCN unified ring and auxiliary ring buffer base addresses, sizes, pointers, arbitration, context IDs, and scratch registers.
- Decode pipeline configuration, dimensions, MPEG2-related fields, and output buffer addressing.
- VCPU cache/noncache aperture setup and indirect VCPU register access.
- LMI client BARs, VMID assignment, arbitration, latency, urgent behavior, swap mode, credits, page-fault handling, and prefetch controls.
- JPEG decode ring control, JPEG address/tiling mode, pitch, output dimensions, soft reset, JRBC preemption, conditional polling timers, and JRBC status/error reporting.

## Dependencies

- Matching register offsets are in `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_0_0_offset.h`.
- Direct include users visible in this tree are:
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/vcn_v5_0_2.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_0.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_1.c`
  - `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_0_2.c`
- VCN 5.0 files use this header family for status, soft-reset, ring, command, interrupt, and power-gating register programming.
- JPEG 5.0 files use this header family for JRBC ring registers, JPEG interrupt/status registers, JPEG address mode, GFX10 address config, tiling-surface registers, and pitch registers.
- Field names here depend on the generated AMD register database. The authoritative field meanings, reset values, and reserved-bit rules are outside this chunk.

## Risks And Invariants

- Numeric shifts and masks are an ASIC contract. A one-bit change can compile cleanly while programming the wrong hardware field.
- Macro spelling is part of the source API. Generated names such as `UVD_LMI_MIF_PRIVACY_CHROMA_64BIT_BAR_HIGH__ADDR_MASK` and repeated indexed families must remain exact for direct references and possible token-pasting patterns.
- The chunk contains many repeated low/high 64-bit BAR pairs and indexed resources. Off-by-one or copied-prefix mistakes would target the wrong LMI client, cache aperture, ring, scratch register, or JPEG buffer.
- Mask constants must match their shifts. Review should verify mask width and position together; checking only the field name is not enough.
- All-ones masks such as `0xFFFFFFFFL` are expected for full-width data, address, scratch, and fence fields. They should not be treated as placeholder values.
- Interrupt status and ack fields are high risk because some hardware blocks use write-one-to-clear or paired enable/status/ack conventions. The header does not encode those access semantics.
- Reset and clock-gating fields are high risk because a wrong mask can leave VCN/JPEG blocks stuck in reset, ungated, or inaccessible during power transitions.
- This is a generated header, so manual edits would create drift from the register specification and from sibling generated offset/default headers.

## Unresolved Cross-Chunk References

- The `SMP_SUVD_CGC_CTRL` register starts before line 2276. This chunk lacks its first shift macros for `SRE_MODE` through `SITE_MODE` and must be merged with the previous chunk for a complete field list.
- The enclosing `uvd_uvddec` address block begins earlier in the file, so this chunk does not show the start of the block or earlier VCN top/clock-gating definitions.
- The `uvd_uvd_jmi0_uvd_jmi_dec` block continues after line 4763. Only the first `UVD_JPEG_DEC_PF_CTRL` field shift is visible here; the remaining prefetch-control masks and later JMI/LMI JPEG controls are in the next chunk.
- Address-level interpretation requires `vcn_5_0_0_offset.h`; this chunk gives field positions but not register addresses.
- Runtime access semantics require the consuming VCN/JPEG driver code and hardware specification. This chunk does not indicate which fields are read-only, write-one-to-clear, reserved, power-gated, or firmware-owned.
