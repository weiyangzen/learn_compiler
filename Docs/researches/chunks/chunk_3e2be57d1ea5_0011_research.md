# Chunk Research: chunk_3e2be57d1ea5_0011

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_sh_mask.h`
Line range: 24762-27140

## Scope

This chunk is a data-only slice of the generated AMD GC 9.2.1 shader-mask header. It contains C preprocessor constants for hardware register bitfield shifts and masks. There are no functions, structs, enums, inline helpers, executable statements, or include-guard transitions visible in this range.

The range starts inside the `RLC_GPM_INT_FORCE_TH0` field group: line 24762 is only the `FORCE_MASK`, while that register's comment and `FORCE__SHIFT` macro are just before this chunk. It then covers a large set of RLC save/restore, UTCL1, interrupt, semaphore, SMU, clock-count, and power-control register field definitions. The chunk crosses into the `gc_pwrdec` address block at line 25325 and covers most of the repeated `CGTS_CU0` through `CGTS_CU15` clock/power control families. It ends in the middle of `CGTS_CU15_TCPI_CTRL_REG`: visible lines include shifts through `TCPI_LS_OVERRIDE__SHIFT`, while the remaining shift and mask macros are after the requested range.

The requested range contains 2,177 visible `#define` lines. The only visible address-block marker is `gc_pwrdec`.

## APIs And Data Defined

The public API surface is the macro namespace exported by this generated header. Consumers use names of the form:

- `<REGISTER>__<FIELD>__SHIFT` for the low bit position of a field.
- `<REGISTER>__<FIELD>_MASK` for the field mask in the register word.

These macros pair with register offsets from the matching GC 9.2.1 offset header. Driver code normally reaches them through AMDGPU field helpers and register access helpers that token-paste register and field names into these generated macro names.

Major visible macro families:

- `RLC_GPM_INT_FORCE_TH0/TH1`, `RLC_GPM_INT_STAT_TH0`, `RLC_SPARE_INT*`, `RLC_RLCV_SPARE_INT*`, and `RLC_CP_EOF_INT*`: RLC interrupt force/status/count and spare interrupt fields.
- `RLC_SRM_*`: SRM enable/control, ARAM/DRAM address and data windows, GPM/RLCV command and FIFO status fields, index-control address/data slots 0-7, busy status, and GPM abort.
- `RLC_CSIB_*`, `RLC_SMU_COMMAND`, `RLC_SMU_ARGUMENT_1` through `RLC_SMU_ARGUMENT_4`, and `RLC_SMU_CLK_REQ`: command/argument/address/length fields for RLC interactions with SMU or related command buffers.
- `RLC_CP_SCHEDULERS`, `RLC_GPM_GENERAL_8` through `RLC_GPM_GENERAL_15`, `RLC_R2I_CNTL_0` through `RLC_R2I_CNTL_3`, and `RLC_DS_CNTL`: full-width scratch/general data fields and scheduler/deep-sleep control fields.
- `RLC_GPM_UTCL1_CNTL_0` through `RLC_GPM_UTCL1_CNTL_2`, `RLC_SPM_UTCL1_CNTL`, `RLC_PREWALKER_UTCL1_CNTL`, and `RLC_PREWALKER_UTCL1_TRIG`: UTCL1 retry timer, drop/bypass/invalidate, fragment-limit, snoop, dirty-VMID, trigger, VMID, permission, and ready fields.
- `RLC_UTCL1_STATUS`, `RLC_UTCL1_STATUS_2`, `RLC_SPM_UTCL1_ERROR_*`, and `RLC_GPM_UTCL1_TH0/TH1/TH2_ERROR_*`: UTCL1 fault/retry/PRT status, UTCL1 ID, client ID, VMID, address, and retry-address fields.
- `RLC_LB_THR_CONFIG_1` through `RLC_LB_THR_CONFIG_4`, `RLC_LBPW_CU_STAT`, `RLC_UTCL2_CNTL`, `RLC_DSM_TRIG`, `RLC_CPG_STAT_INVAL`, and GPU clock-count capture pairs: threshold/config/status and clock accounting fields.
- `RLC_CGCG_CGLS_CTRL_3D` and `RLC_CGCG_RAMP_CTRL_3D`: 3D CGCG/CGLS control fields for enablement, delay, hysteresis, and ramp timing.
- `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`: `gc_pwrdec` shader-module power control, debug/readback selectors, read-data, and TCC disable masks.
- `CGTS_CU0` through `CGTS_CU15` repeated per-CU control families: `SP0_CTRL_REG`, `LDS_SQ_CTRL_REG`, `TA_SQC_CTRL_REG`, `SP1_CTRL_REG`, `TD_TCP_CTRL_REG`, and `TCPI_CTRL_REG`. These expose clock/power override fields for SP, LDS, SQ, TA, SQC, TD, TCPF, and TCPI sub-blocks, including override, busy-override, light-sleep override, and SIMD-busy override bits.

## Control Flow

There is no runtime control flow in this chunk. The ordering is generated declaration order grouped by hardware register, with a transition from RLC-related registers to the `gc_pwrdec` block.

The typical consuming flow is indirect:

1. GC 9.2.1 code includes `gc_9_2_1_offset.h` and `gc_9_2_1_sh_mask.h`.
2. Driver code selects a register offset, then uses generated mask/shift names directly or through helpers such as `REG_SET_FIELD`, `REG_GET_FIELD`, or SOC15 field-write helpers.
3. The helper combines the caller's value with the field's `_MASK` and `__SHIFT` constants.
4. The resulting value is used in MMIO reads/writes or golden-register programming against GC hardware.

Because all definitions are compile-time constants, this chunk affects runtime behavior only through later code that consumes these values. A bad constant would compile normally but program or decode the wrong hardware bits.

## State And Data Effects

The chunk itself has no mutable state and performs no reads or writes. Its constants describe bit layout for mutable hardware state owned by RLC, UTCL1/UTCL2, SMU-facing RLC command paths, GPU clock-count capture logic, CGCG/CGLS controls, and `gc_pwrdec` CU power-gating/clock-gating control registers.

Visible hardware state represented by this slice includes:

- SRM memory-window state for ARAM/DRAM and indexed save/restore data.
- RLC command, status, interrupt, semaphore, spare, and scheduler-visible state.
- UTCL1 control and fault/error reporting state, including VMIDs, client IDs, retry/fault/PRT flags, and address halves.
- Prewalker trigger, address, and size state for UTCL1 prewalk behavior.
- Deep-sleep, clock-count capture, SMU command/argument, CPG invalidation, and clock-request state.
- Per-CU graphics power-decoder controls for shader and cache sub-block light sleep, busy overrides, SIMD-busy overrides, and readback/debug selectors.

The header does not encode access policy. Some fields are likely control bits, some are status/readback bits, and some may be write-one-to-clear or latched by hardware, but those semantics must come from hardware documentation and the consuming driver code.

## Dependencies

- Direct in-tree includes for this exact header are `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/vega12_inc.h` and `sources/linux/drivers/gpu/drm/amd/amdgpu/gfxhub_v1_1.c`.
- The matching register-offset dependency is `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_2_1_offset.h`; this chunk supplies field layouts while the offset header supplies register addresses.
- The macro API depends on AMDGPU helper conventions such as `REG_SET_FIELD`, `REG_GET_FIELD`, `WREG32_FIELD15`, SOC15 register-offset helpers, and direct mask usage. These helpers require exact generated names and suffixes.
- Broader GC 9 code uses many same-named fields from this register-map family, for example `gfx_v9_0.c` uses `RLC_SRM_CNTL`, `RLC_SRM_ARAM_ADDR/DATA`, `RLC_SRM_INDEX_CNTL_ADDR/DATA`, and `RLC_GPM_UTCL1_CNTL_*` in SRM setup and golden-register programming.
- Hardware meaning depends on AMD GC 9.2.1 register specifications that are not present in this chunk. Reset values, legal enum values, side effects, and read/write permissions cannot be derived from these macro definitions alone.

## Risks And Invariants

- The main invariant is generated register-map fidelity. Manual edits to any shift or mask can silently corrupt hardware programming while leaving C compilation unaffected.
- Shift/mask pairs must stay consistent. For example, single-bit enables such as `SRM_ENABLE`, `AUTO_INCR_ADDR`, `VALID`, and `CAPTURE` must align with their one-bit masks, while multi-bit fields such as `SIZE`, `START_OFFSET`, `VMID`, `CLIENT_ID`, `TCPI`, and `SM_MODE` must keep their intended widths.
- Partial chunk boundaries are easy to misread. `RLC_GPM_INT_FORCE_TH0` is missing its comment and shift macro in this range, and `CGTS_CU15_TCPI_CTRL_REG` is missing its final two shift macros and all masks in this range.
- Repeated register families must remain numerically regular where hardware expects instance repetition: SRM index-control slots 0-7, RLC GPM UTCL1 controls 0-2, UTCL1 thread error groups TH0-TH2, SMU arguments 1-4, semaphores 0-3, GPU clock-count pairs 1-2, and CGTS CU0-CU15 sub-block controls.
- Several fields intentionally cover reserved bits. `RESERVED`, `RESERVED_16`, `RESERVED_30_29`, `RESERVED1`, and misspelled generated names such as `RESRVED` are part of the generated API and should not be normalized or removed during cleanup.
- Some field names already contain `MASK`, producing macro names like `RLC_DS_CNTL__GFX_CLK_DS_RLC_BUSY_MASK_MASK`. This is generated naming, not a duplicate suffix bug.
- Full-width `0xFFFFFFFFL` data fields are common in this chunk. Treating them as normal narrow fields or applying extra shifts would break command/data/address payload programming.
- Address and size halves use mixed widths: many LSB fields are full 32-bit, while MSB fields may expose only 16 bits or 2 bits. Consumers must combine these with the corresponding offset/header definitions and hardware alignment rules.
- Power/clock-gating override fields in `CGTS_*` registers can affect CU sub-block availability and busy detection. Incorrect read-modify-write usage could force light-sleep or busy override behavior unexpectedly, but the exact runtime consequences are outside this header.

## Unresolved Cross-Chunk References

- Lines before 24762 contain the start of `RLC_GPM_INT_FORCE_TH0`, including its register comment and `FORCE__SHIFT` macro.
- Lines after 27140 contain the rest of `CGTS_CU15_TCPI_CTRL_REG`, including `TCPI_SIMDBUSY_OVERRIDE__SHIFT`, `RESERVED__SHIFT`, and all visible masks for that register, followed by later `gc_pwrdec` clock-control groups.
- Earlier chunks contain preceding RLC GPM log/interrupt disable definitions that are adjacent to this range and may complete the interrupt-control story.
- Later chunks likely continue the `gc_pwrdec` block beyond CU TCPI controls, so this slice cannot describe the full power-decoder register map.
- Register offsets, base indexes, and absolute MMIO address construction are outside this file's line range and require `gc_9_2_1_offset.h` plus SOC15 base data.
- Runtime users for many `CGTS_*` power-control fields were not established from this chunk alone; a merged per-file or subsystem pass would need to trace whether they are directly consumed or present for generated register-map completeness.
