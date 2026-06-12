# Chunk Research: chunk_c0233a996e9b_0011

Source: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_1_sh_mask.h`
Line range: 24785-27142

## Scope

This chunk is a generated AMDGPU GC 9.1 register bitfield header segment. It exports C preprocessor macros only: each visible register field is represented by a `__SHIFT` constant and a matching `_MASK` constant. There are no functions, structs, runtime branches, or direct MMIO operations in this range.

The chunk starts inside the RLC/SRM index-control group at `RLC_SRM_INDEX_CNTL_ADDR_3` and ends in the middle of `CGTT_IA_CLK_CTRL`, after only its first four shift definitions.

## API Surface

The public API is the macro namespace consumed by GC 9.1 AMDGPU code and companion generated register-offset headers. Important macro families in this slice are:

- `RLC_SRM_INDEX_CNTL_ADDR_3` through `_7`: 16-bit `ADDRESS` fields with upper bits marked reserved.
- `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`: full-width 32-bit `DATA` fields.
- RLC SRM/CSIB/SMU interface fields: `RLC_SRM_STAT`, `RLC_SRM_GPM_ABORT`, `RLC_CSIB_ADDR_LO`, `RLC_CSIB_ADDR_HI`, `RLC_CSIB_LENGTH`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1`, and `RLC_SMU_ARGUMENT_2`.
- RLC command-processor scheduling and scratch/general data fields: `RLC_CP_SCHEDULERS`, `RLC_GPM_GENERAL_8` through `_12`, `RLC_R2I_CNTL_0` through `_3`, and `RLC_LB_THR_CONFIG_1` through `_4`.
- UTCL1 control, status, trigger, and error fields: `RLC_GPM_UTCL1_CNTL_0` through `_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_TRIG`, address/size LSB/MSB registers, `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, `RLC_SPM_UTCL1_ERROR_*`, and `RLC_GPM_UTCL1_TH{0,1,2}_ERROR_*`.
- RLC clock/deep-sleep control and interrupt/semaphore fields: `RLC_CGCG_CGLS_CTRL_3D`, `RLC_CGCG_RAMP_CTRL_3D`, `RLC_SEMAPHORE_0`, `RLC_SEMAPHORE_1`, `RLC_CP_EOF_INT`, `RLC_CP_EOF_INT_CNT`, `RLC_SPARE_INT`, `RLC_UTCL2_CNTL`, `RLC_LBPW_CU_STAT`, `RLC_DS_CNTL`, and `RLC_RLCV_SPARE_INT`.
- `gc_pwrdec` clock/power gating fields: `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, `CGTS_USER_TCC_DISABLE`, per-CU `CGTS_CU{0..15}_*` control registers, per-CU `CGTS_CU{0..15}_TCPI_CTRL_REG`, and top-level `CGTT_SPI_CLK_CTRL`, `CGTT_PC_CLK_CTRL`, `CGTT_BCI_CLK_CTRL`, `CGTT_VGT_CLK_CTRL`, plus the beginning of `CGTT_IA_CLK_CTRL`.

## Control Flow

There is no executable control flow in this chunk. Runtime behavior is indirect: driver code includes these macros when composing, masking, shifting, or decoding 32-bit register values. Any sequencing requirements, polling loops, or register write ordering are implemented elsewhere.

Visible register semantics imply likely external flows:

- SRM access code can select an index address with `RLC_SRM_INDEX_CNTL_ADDR_*`, exchange data through `RLC_SRM_INDEX_CNTL_DATA_*`, poll `RLC_SRM_STAT__SRM_BUSY_MASK`, or force an abort with `RLC_SRM_GPM_ABORT__ABORT_MASK`.
- SMU command paths can place command IDs and two arguments into `RLC_SMU_COMMAND` and `RLC_SMU_ARGUMENT_*`.
- UTCL1/prewalker flows can configure timer/drop/bypass/invalidate/snoop behavior, program address and size ranges, set VMID and permissions in `RLC_PREWALKER_UTCL1_TRIG`, and observe busy/fault/retry/PRT/error state through status/error registers.
- Clock-gating code can use `RLC_CGCG_*`, `CGTS_*`, and `CGTT_*` masks to enable, override, or tune gating behavior for shader, texture, geometry, primitive, PC, BCI, SPI, and related blocks.

## State Represented

The RLC part of the chunk models several state classes:

- SRM indexed access state: address slots, data slots, busy/busy-delay status, and GPM abort request.
- CSIB and SMU command state: low/high address, length, command word, arguments, and CP scheduler byte lanes.
- UTCL1 control state: XNACK redo timers, drop mode, bypass, invalidate, fragment-limit mode, snoop forcing, dirty VMID forcing, and reserved bits for GPM threads, SPM, and the prewalker.
- UTCL1 status and fault state: busy and stall-on-transaction indicators for GPM threads, SPM, and prewalker; fault/retry/PRT detection; UTCL1 IDs; translated request error type, VMID, and split address fields.
- RLC power management state: CGCG/CGLS enable bits, idle thresholds, sleep mode, ramp units, deep-sleep busy masks, live CU counts, semaphores, EOF/spare interrupt latches, and full-width scratch/config payloads.

The `gc_pwrdec` part models clock/power-gating state:

- Global shader-module gating configuration through `CGTS_SM_CTRL_REG`, including on/off sequencing, MGCG enable, mode selection, overrides, light-sleep override, and monitor address fields.
- Readback and disable controls through `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`.
- Per-CU power gating/clock gating controls for CU0-CU15. Most CU control registers follow repeated low-half/high-half field groups for paired units such as SP00/SP01, LDS/SQ, TA/SQC, SP10/SP11, and TD/TCP. Fields include 7-bit state/control values, override bits, 2-bit busy override fields, light-sleep override bits, and SIMD-busy override bits.
- Per-CU TCPI controls with the same 7-bit value plus override, busy override, light-sleep override, SIMD-busy override, and reserved upper bits.
- Top-level `CGTT_*_CLK_CTRL` timing and override state: on delay, off hysteresis, group/core/block overrides, register override bits, soft-stall overrides, and selected block-specific fields such as PC read/write clock enable override and VGT perf/core-stage overrides.

## Dependencies

This header segment depends on consumers knowing the corresponding register offsets and access mechanisms. Those are not defined in this `*_sh_mask.h` chunk and normally come from matching `gc_9_1_*_offset.h`/register headers or AMDGPU helper macros.

The macros are coupled to:

- The GC 9.1 ASIC register specification from which this file was generated.
- AMDGPU register access helpers that combine `*_MASK` and `__SHIFT` values with MMIO or indirect register offsets.
- Adjacent chunks in the same file for complete register definitions split by line range.
- Other architecture-generation headers with similar names, which may look structurally similar but must not be substituted without confirming the target ASIC family.

## Risks

- These macros expose hardware contracts, so an incorrect mask or shift silently corrupts register programming. The file appears generated; hand edits would be high risk unless regenerated from the authoritative register database.
- Many field names are repeated across CU indices and sub-blocks. Copy/paste use in driver code can easily select the wrong CU, SP half, or paired block field while still compiling.
- Reserved masks are explicitly published. Consumers should preserve reserved bits during read-modify-write unless a register contract says otherwise.
- Several full-width `DATA`, `ARG`, `CMD`, and `READ_DATA`-style fields do not describe semantic ranges. Higher-level code must validate command encodings, address alignment, VMID, and permission semantics externally.
- The `CGTS_CU{0..15}_TA_SQC_CTRL_REG` pattern is not present for every CU in this chunk with identical line counts: some CU TA/SQC blocks expose paired TA/SQC fields, while others in this line range have only a 10-definition block. Consumers should trust the exact generated macro set for each register rather than assuming uniform paired-field availability.
- `RLC_DSM_TRIG` appears only as a comment marker in this range with no visible field macros before `RLC_UTCL1_STATUS`; any consumer needing DSM trigger fields must resolve them outside this chunk.
- The line range ends before `CGTT_IA_CLK_CTRL` is complete. A merged analysis must combine this chunk with the following chunk before describing or validating that register.

## Unresolved Cross-Chunk References

- The first visible SRM address register is `RLC_SRM_INDEX_CNTL_ADDR_3`; `_0` through `_2` likely appear in an earlier chunk and are needed for the complete SRM index-control set.
- The chunk includes `RLC_DSM_TRIG` as a bare register comment but no field definitions in the requested range. Its actual fields may be in an adjacent line range or may intentionally have no generated masks.
- `CGTT_IA_CLK_CTRL` starts at line 27138 and continues beyond line 27142. Only `ON_DELAY`, `OFF_HYSTERESIS`, `SOFT_STALL_OVERRIDE7`, and `SOFT_STALL_OVERRIDE6` shifts are visible here; masks and remaining fields are cross-chunk.
- Register offsets, reset values, and default programming sequences are outside this `sh_mask` chunk and must be gathered from companion generated headers and driver implementation files.
