# Chunk Research: chunk_150993da6ba1_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_sh_mask.h`
Line range: 1-2378

## Scope

This chunk is the opening slice of the generated VCN 5.3.0 register field mask header. It contains the AMD/MIT-style license, the start of the include guard `_vcn_5_3_0_SH_MASK_HEADER`, address-block comments, and 2,181 C preprocessor definitions for register field shifts and masks.

There are no C functions, structs, enums, inline helpers, or executable statements in this range. The API surface is macro data: `REGISTER__FIELD__SHIFT` constants identify the low bit position of a hardware field, and `REGISTER__FIELD_MASK` constants identify the field mask inside a 32-bit register value.

## APIs And Data Defined

The visible definitions cover three address blocks and several large register families:

- `uvdctxind` begins the file and defines memory clock-gating/power-gating control fields: `UVD_CGC_MEM_CTRL`, `UVD_CGC_CTRL2`, `UVD_CGC_MEM_DS_CTRL`, `UVD_CGC_MEM_SD_CTRL`, `UVD_SW_SCRATCH_00` through `UVD_SW_SCRATCH_15`, and `UVD_IH_SEM_CTRL`.
- `lmi_adp_indirect` defines local memory interface and memory-check fields: `UVD_LMI_CRC*`, `UVD_LMI_SWAP_CNTL2`, first- and second-level `UVD_MEMCHECK_*_INT_{EN,STAT,ACK}` blocks for system and VCPU interrupt reporting/acknowledgment.
- `uvd_uvd_pg_dec` defines VCN/UVD power, DPG, scratch, doorbell, ring, feature, error, counter, and status fields. Examples include `UVD_IPX_DLDO_CONFIG`, `UVD_IPX_DLDO_STATUS`, `UVD_POWER_STATUS`, `UVD_JPEG_POWER_STATUS`, `UVD_DPG_LMA_*`, `UVD_SCRATCH1` through `UVD_SCRATCH15`, `UVD_FREE_COUNTER_REG`, VCPU cache base/VMID fields, `UVD_REG_FILTER_EN`, `UVD_SECURITY_REG_VIO_REPORT`, `UVD_FW_VERSION`, `UVD_PF_STATUS`, `VCN_FEATURES`, `VCN_UMSCH_CNTL`, JPEG/RB doorbell controls, AGDB controls/masks, `VCN_RB_ENABLE`, `VCN_RB_WPTR_CTRL`, and many ring read/write pointer registers.
- `uvd_uvddec` starts at line 1375 and defines decode/clock-gating fields. The chunk includes `UVD_TOP_CTRL`, `UVD_CGC_GATE`, `UVD_CGC_CTRL`, and a repeated SUVD clock-gating layout for `AVM`, `EFC`, `ENT`, `IME`, `PPU`, `SAOE`, `SCM`, `SDB`, `SIT0_NXT`, `SIT1_NXT`, `SIT2_NXT`, `SIT`, `SMPA`, and the beginning of `SMP_SUVD_CGC_GATE`.

The repeated SUVD clock-gating blocks share a 32-bit layout for decode subblocks and codec paths, including `SRE`, `SIT`, `SMP`, `SCM`, `SDB`, H.264, HEVC, VP9, AV1, FBC, EFC, SAOE, IME, SITE, and SMPA-related gates. The final visible register, `SMP_SUVD_CGC_GATE`, is incomplete in this chunk: lines 2332-2378 include all shifts and masks only through `SCLR_MASK`.

## Control Flow

There is no runtime control flow in this chunk. The only compile-time behavior is normal header inclusion guarded by `_vcn_5_3_0_SH_MASK_HEADER`.

Consumers use these macros indirectly in register-programming flows:

1. Include `vcn_5_3_0_offset.h` for register addresses and this header for field masks/shifts.
2. Build or decode 32-bit register values with shift/mask expressions, AMDGPU register helper macros, or direct `WREG32*`/`RREG32*` operations.
3. Write those values to VCN/JPEG/UVD MMIO registers or poll/read back status fields.

The field groups in this chunk support flows for memory low-power modes, interrupt-status cleanup, LMI CRC/swap/memcheck diagnostics, VCN dynamic power gating, JPEG power state, firmware/version/status reporting, ring/doorbell setup, AGDB routing, VCPU error reporting, performance counters, and decode block clock gating.

## State And Data Effects

The chunk has no mutable software state and performs no reads or writes itself. Its constants describe mutable hardware state:

- Clock and memory power state bits gate LMI, MPC, MPRD, WCB, UDEC, SYS, VCPU, MIF, LCM, MMSCH, MPC1, and SUVD codec/decode subblocks.
- Interrupt status and acknowledgment fields represent hardware-reported memory-check errors for decode, JPEG, doorbell, cache, DMA, and related VCN paths.
- DPG and DLDO fields control or report VCN/JPEG power gating, local-memory access, pause state, and power-status transitions.
- Scratch, firmware version, PF status, GPU IOV status, and feature registers expose firmware/virtualization/status data to driver code.
- Ring and doorbell fields describe hardware command queues and write-pointer behavior for JPEG, RB1-RB4, UMSCH, audio, output, and RBC rings.
- Error-detection and address-bound registers describe VCPU protected ranges and violation/error metadata.

Because this is generated-style compile-time data, the main effect of a bad definition is not local memory corruption in this file. It is silent hardware misprogramming in consumers that preserve, clear, set, or poll the wrong bit.

## Dependencies

- The matching register-address header is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/vcn/vcn_5_3_0_offset.h`; this chunk supplies field layout only, not MMIO addresses.
- The exact VCN 5.3.0 consumer found in this tree is `sources/linux/drivers/gpu/drm/amd/amdgpu/jpeg_v5_3_0.c`, which includes both `vcn_5_3_0_offset.h` and `vcn_5_3_0_sh_mask.h`.
- `jpeg_v5_3_0.c` visibly uses some macros from this chunk, including `UVD_IPX_DLDO_CONFIG_ONO1__ONO1_PWR_CONFIG__SHIFT`, `UVD_IPX_DLDO_STATUS__ONO1_PWR_STATUS_*`, `UVD_JPEG_POWER_STATUS__JPEG_POWER_STATUS_MASK`, `UVD_JPEG_POWER_STATUS__JPEG_PG_MODE_MASK`, and `VCN_JPEG_DB_CTRL__OFFSET__SHIFT`/`EN_MASK`.
- Register access depends on AMDGPU/SOC15 helper APIs such as `SOC15_REG_OFFSET`, `RREG32_SOC15`, `WREG32_SOC15`, `WREG32_P`, and `SOC15_WAIT_ON_RREG`, plus the generated `reg...` names from the offset header.
- Similar macro names appear in other VCN/UVD generations. These names are not interchangeable contracts; the numeric masks and available fields must be treated as VCN 5.3.0-specific data.

## Risks And Invariants

- Numeric fidelity is the critical invariant. A single incorrect shift or mask can change power-gating, interrupt, ring, doorbell, or decode clock-gating behavior without causing a compile error.
- Macro spelling is part of the C API. Token-pasting helpers and direct references require the exact `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD_MASK` names.
- Many fields are one-bit enables/status flags, but some are multi-bit ranges and some cover the full 32-bit register. Consumers must apply both the mask and shift rather than assuming boolean fields.
- Repeated ring, scratch, AGDB, and SUVD clock-gating blocks must remain aligned by instance suffix and subblock prefix. Copy/paste drift across repeated definitions would compile but target the wrong queue, mask slot, or clock gate.
- Interrupt `STAT` and `ACK` layouts are closely related but not semantically identical in use; treating status bits as writable controls or ack bits as passive status would be a driver bug.
- The chunk starts at the include guard but does not include the closing `#endif`; validators must account for file-level structure outside this range.
- The chunk ends mid-register. Completeness checks on `SMP_SUVD_CGC_GATE` require the next chunk.

## Unresolved Cross-Chunk References

- Lines after 2378 complete `SMP_SUVD_CGC_GATE`, beginning with `SMP_SUVD_CGC_GATE__UVD_SC_MASK` and continuing through the remaining masks up to `SMPA_MASK`.
- The next chunk also starts the following `SRE_SUVD_CGC_GATE` register family; any merged per-file summary should connect this chunk's repeated SUVD clock-gating pattern with later subblock instances.
- The closing include guard and later VCN/JPEG/UVD register field families are outside this chunk.
- The matching offsets, base-index metadata, and absolute register addresses are outside this file in `vcn_5_3_0_offset.h`.
- Runtime semantics for the fields are implemented in driver files such as `jpeg_v5_3_0.c` and potentially shared VCN/JPEG helper code outside this chunk; this header alone does not show when each register is read, written, or polled.
