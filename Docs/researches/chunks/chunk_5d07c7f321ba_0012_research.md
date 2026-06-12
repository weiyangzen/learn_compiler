# Chunk Research: chunk_5d07c7f321ba_0012

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_sh_mask.h`
Line range: 27100-29470

## Scope

This chunk is a middle slice of the generated GC 9.4.3 shift/mask header. It defines C preprocessor constants for register bitfield positions and masks; it does not define register offsets. The matching addresses live in `gc_9_4_3_offset.h`.

The requested range starts inside `RLC_SRM_INDEX_CNTL_ADDR_0`: line 27100 contains `RLC_SRM_INDEX_CNTL_ADDR_0__RESERVED__SHIFT`, while the preceding line 27099 contains `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT`. The range ends inside `CGTS_CU10_TCPI_CTRL_REG`: line 29470 contains `CGTS_CU10_TCPI_CTRL_REG__TCPI_OVERRIDE__SHIFT`, and the remaining shifts/masks for that register continue after the chunk.

The visible range contains 2,179 `#define` lines, with 1,090 `__SHIFT` macros and 1,097 `_MASK` macros. The mismatch is expected because both boundaries split register blocks: the first visible register is missing one shift from the previous chunk, and the final visible register has only two visible shifts and no visible masks.

## APIs And Data Defined

- The API surface is generated macro data in the form `<REGISTER>__<FIELD>__SHIFT` and `<REGISTER>__<FIELD>_MASK`.
- These macros are consumed by AMDGPU/KFD field helpers such as `REG_SET_FIELD()` and `REG_GET_FIELD()`, which paste the register and field names into the generated macro identifiers.
- The chunk contains no functions, structs, enums, typedefs, inline helpers, variables, include guards, or executable C statements.
- Mask constants are 32-bit `L`-suffixed hexadecimal literals. Common patterns include full-word payload masks such as `0xFFFFFFFFL`, low-bit status masks, high reserved masks, and paired low/high halfword fields for two units in one register.

Major visible register families include:

- RLC save/restore memory indexed-control registers: `RLC_SRM_INDEX_CNTL_ADDR_0` through `_7` and `RLC_SRM_INDEX_CNTL_DATA_0` through `_7`.
- RLC SRM, CSIB, SMU, scheduler, general-purpose, semaphore, interrupt, spare interrupt, GPU clock count, and capture registers.
- UTCL1 control/status/error registers for GPM threads, SPM, and prewalker paths, including XNACK redo timer, drop/invalidate/fragment/snoop controls, busy/stall status, translated request error fields, VMID fields, and address fragments.
- RLC prewalker trigger/address/size controls and UTCL2 controls.
- RLC DSM/error-injection controls: `RLC_DSM_CNTL`, `RLC_DSM_CNTLA`, `RLC_DSM_CNTL2`, and `RLC_DSM_CNTL2A`, with fields for RLCG/RLCV instruction RAM, scratch RAM, TCTAG RAM, SPM scratch RAM, SRM data RAM, SRM address RAM, shader-engine scratch RAM lanes, and inject delay selection.
- RLC correctable/uncorrectable error status registers with validity flags, address fragments, memory IDs, ECC/parity/other/poison indicators, error info, and count fields.
- The `addressBlock: xcd0_gc_pwrdec` group, starting at line 27700, for CGTS power/clock-gating and disable-control fields.
- CGTS global controls: `CGTS_SM_CTRL_REG`, `CGTS_RD_CTRL_REG`, `CGTS_RD_REG`, `CGTS_TCC_DISABLE`, and `CGTS_USER_TCC_DISABLE`.
- Repeated CGTS per-CU control registers for CUs 0-15: `SP0`, `LDS_SQ`, `TA_SQC`, `SP1`, and `TD_TCP` register layouts, plus the beginning of `TCPI` register layouts for CUs 0-10.

## Control Flow

There is no runtime control flow in this chunk. The effective flow is compile-time macro expansion followed by runtime MMIO in consumer code:

1. A GC 9.4.3 consumer includes this shift/mask header, usually with `gc_9_4_3_offset.h`.
2. Driver code reads, composes, or modifies a 32-bit register value using helpers such as `RREG32_SOC15()`, `WREG32_SOC15()`, `SOC15_REG_OFFSET()`, or KFD/amdgpu wrapper functions.
3. Field helpers such as `REG_SET_FIELD(value, REG, FIELD, x)` and `REG_GET_FIELD(value, REG, FIELD)` expand to the matching `REG__FIELD_MASK` and `REG__FIELD__SHIFT` constants from this file.
4. The helper masks, shifts, and merges or extracts the requested bitfield.

The macros therefore affect hardware behavior indirectly. A wrong bit position or mask in this file can make otherwise correct driver code program or decode the wrong RLC, UTCL1, DSM, error-status, CGTS, CU, TCC, or TCPI field.

## State And Data Effects

- This chunk has no mutable software state and performs no MMIO itself.
- It describes hardware register layout state. Consumers use these constants to interpret status registers and to construct writes to control registers.
- RLC SRM index/data fields determine how save/restore memory index payloads are addressed and written by external routines.
- RLC/SMU command and argument fields expose full-register command payloads; scheduler and general-purpose fields expose packed or full-width control data.
- UTCL1 and prewalker fields affect or report translation/cache behavior: retry timer counts, drop mode, invalidate requests, fragment limit mode, force snoop, busy/stall status, request-error type, VMID, and error address fragments.
- DSM fields describe RAM irritator and error-injection controls. These are diagnostic or validation-oriented knobs, and incorrect writes may intentionally inject or simulate hardware errors.
- UE/CE status fields expose error reporting state, including validity, address, memory ID, ECC/parity/other/poison type, info fields, and counters.
- CGTS fields define clock/power-gating policy and override state for shader microblocks: sequence delays, MGCG enable, SM mode, light-sleep override, TCC disable masks, and per-CU SP/LDS/SQ/TA/SQC/TD/TCPF/TCPI override and busy/light-sleep/SIMD-busy controls.
- Reserved masks document bit occupancy. Read-modify-write code should preserve reserved bits unless the hardware sequence explicitly requires a different value.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/gc/gc_9_4_3_offset.h` supplies the matching `reg*` address and `*_BASE_IDX` definitions. For example, this chunk's field names correspond to offsets such as `regRLC_SRM_INDEX_CNTL_ADDR_0`, `regRLC_DSM_CNTL`, `regCGTS_SM_CTRL_REG`, and `regCGTS_CU10_TCPI_CTRL_REG`.
- Direct includes of this GC 9.4.3 mask header are visible in `amdgpu/gfx_v9_4_3.c`, `amdgpu/gfxhub_v1_2.c`, `amdgpu/amdgpu_amdkfd_gc_9_4_3.c`, and `amdkfd/kfd_device_queue_manager_v9.c`.
- Field helpers are defined in `amdgpu/amdgpu.h`: `REG_FIELD_SHIFT`, `REG_FIELD_MASK`, `REG_SET_FIELD`, and `REG_GET_FIELD` paste tokens into this header's generated macro names.
- MMIO and SOC15 address helpers outside this chunk, including `SOC15_REG_OFFSET()` and RREG/WREG variants, are needed to turn the offset header plus these field macros into actual register reads and writes.
- Hardware semantics come from the GC 9.4.3 ASIC register database or documentation that generated this header; this chunk only exposes bit positions and masks, not legal values, reset values, access permissions, or sequencing requirements.

## Risks And Invariants

- Macro names are a source-level ABI for token-pasting helpers. Renaming a register or field macro breaks consumers even when numeric values are unchanged.
- Shift/mask pairs must remain aligned. A single-bit drift in fields such as `TCPI_LS_OVERRIDE`, `RLC_DSM_CNTL2__INJECT_DELAY`, or `RLC_UE_ERR_STATUS_HIGH__ERR_INFO` can silently alter unrelated hardware state.
- The chunk starts and ends inside register blocks. Local pair-count validation must account for `RLC_SRM_INDEX_CNTL_ADDR_0__ADDRESS__SHIFT` before line 27100 and the rest of `CGTS_CU10_TCPI_CTRL_REG` after line 29470.
- Repeated CGTS CU blocks are highly mechanical but not perfectly uniform. Several odd-numbered `TA_SQC` registers in the visible range expose only the `TA` half, while even-numbered or other visible CUs often expose both `TA` and `SQC` halves. Tooling should not assume every CU has identical field counts.
- `CGTS_TCC_DISABLE` in this GC 9.4.3 chunk uses `WRITE_DIS` plus `TCC_DISABLE`, while other GC generations may expose additional high disable fields. Cross-generation reuse must compare exact field names.
- Full-width masks such as `*_DATA_MASK`, `*_ADDRESS_MASK`, `*_LENGTH_MASK`, `*_CMD_MASK`, and `*_ARG_MASK` do not imply identical semantics; they may represent payload data, address fragments, lengths, commands, counters, or status words.
- Reserved masks are not normal writable feature fields. Clearing or setting them by direct mask arithmetic can violate hardware reserved-bit requirements.
- Some generated field spellings are intentionally mixed-case, including `Translated_ReqError`, `Translated_ReqErrorVmid`, `StallOnTrans`, and `CPG_stat_inval`; case changes break preprocessor lookup.
- DSM and error-injection fields are especially risky for runtime writes because they can enable RAM irritators or error injection. Consumer code should gate such access behind the intended diagnostic paths.

## Unresolved Cross-Chunk References

- The preceding chunk contains the start of `RLC_SRM_INDEX_CNTL_ADDR_0`, including the `ADDRESS__SHIFT` line and the preceding `RLC_SRM_RLCV_COMMAND_STATUS` block.
- The following chunk contains the remainder of `CGTS_CU10_TCPI_CTRL_REG`, including its remaining shifts and masks, then continues with later TCPI/CU/power-decoding fields.
- The actual register addresses for all visible field blocks are in `gc_9_4_3_offset.h`, not in this chunk.
- Driver code that sequences RLC SRM programming, UTCL1/prewalker programming, DSM/error-injection operations, and CGTS override policy lives outside this header. This report identifies the field contracts but cannot validate those runtime sequences from this chunk alone.
- Legal values for enumerated fields such as `SM_MODE`, `BASE_MODE`, `ROW_MUX_SEL`, `REG_MUX_SEL`, `PRIME_MODE`, DSM data-select fields, and error-injection delay controls are not defined here.
