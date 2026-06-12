# Chunk Research: chunk_60fa23e229e6_0001

Source path: `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`  
Line range: 1-4535

## Scope

This chunk is the first 4,535 lines of a generated AMD SMU 7.0.1 register bitfield mask header. It contains the license block, the opening include guard `SMU_7_0_1_SH_MASK_H`, and flat C preprocessor constants for register field masks and shifts. There are no functions, structs, enums, variables, branches, loops, or direct register accesses.

Within the requested range there are 4,510 `#define` lines. One is the include guard definition; the remaining generated register-field surface has 2,255 `_MASK` constants and 2,254 `__SHIFT` constants because the chunk ends after `CG_FREQ_TRAN_VOTING_0__GRBM_10_FREQ_THROTTLING_VOTE_EN_MASK` and before its matching shift line.

Major visible register families are:

- Lines 27-304: clocking and PLL control fields, including SMC indirect access, DCLK/VCLK/ECLK/ACLK divider controls, DFS bypass controls, SPLL functional controls, spread spectrum, clock pin controls, thermal clock control, miscellaneous clock control, PLL test controls, and ADFS clock bypass.
- Lines 305-452: SMC indirect access, indexed SMC data windows, SMC message/response/argument mailboxes, SYSCON reset/clock controls, program counter, and scratch fields.
- Lines 453-620: GPIO pad state, pin straps, interrupt status/acknowledge/enable/type/polarity, external trigger control, receiver selection, pull-up, and pull-down fields.
- Lines 621-818: FPS counter, SMU indirect access, RCU microcontroller events and miscellaneous controls, fuse/strap fields, PLL operating frequency, SMU status, firmware, input data, and efuse fields.
- Lines 819-2598: `DPM_TABLE_1` through `DPM_TABLE_510`, a large generated table surface for dynamic power-management data such as SCLK/VCLK/DCLK/ECLK thresholds, voltage identifiers, BAPM parameters, activity levels, leakage, CAC, NB P-states, boot levels, and temperature/gradient values.
- Lines 2599-2668: firmware flags, TDC status/average/VRM limit fields, feature status bits, and entity temperature fields.
- Lines 2669-3508: memory-controller DRAM timing tables and MC register tables.
- Lines 3509-3774: fan table, soft register table, and PM fuse table fields.
- Lines 3775-4030: `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`, each exposing a full 32-bit status payload field.
- Lines 4031-4374: thermal interrupt, thermal control/status, FDO fan/tachometer, thermal straps, and TMON0 left/right diode plus internal/debug sensor data.
- Lines 4375-4535: general power-management, CNB power-management, SCLK power-management, target/current profile index, and the beginning of clock-frequency transition voting register 0.

## APIs And Macro Surface

The exported API is a generated macro namespace:

- `<REGISTER>__<FIELD>_MASK` gives the raw bit mask for a field inside a 32-bit register value.
- `<REGISTER>__<FIELD>__SHIFT` gives the bit position used to pack or unpack that field.
- Full-width fields use `0xffffffff` masks with shift `0x0`, for example SMC data windows, DPM table words, PM status words, and many memory/register table entries.
- Single-bit enable/status fields use one-hot masks and matching shifts, for example `SPLL_RESET`, `GLOBAL_PWRMGT_EN`, `DYNAMIC_PM_EN`, or thermal interrupt bits.
- Multi-bit packed fields expose contiguous masks, for example clock dividers, PLL feedback/reference dividers, DPM level indexes, fan/tachometer counters, temperature values, and target/current profile indexes.

The macro names are consumed as compile-time constants by AMDGPU and PowerPlay code. Direct include users visible in this repository include `cik.c`, `uvd_v4_2.c`, `vce_v2_0.c`, `ci_baco.c`, and `ci_smumgr.c`; these files include the matching address header `smu_7_0_1_d.h` together with this mask header. `display/dc/gpio/dce80/hw_translate_dce80.c` includes `smu_7_0_1_d.h` but not this mask file, so it depends only on addresses.

## Control Flow

There is no runtime control flow in this chunk. The operational pattern is external and compile-time:

1. A C source file includes `smu_7_0_1_d.h` for register addresses and this header for field layout.
2. Runtime code reads an SMU, clock, power, thermal, GPIO, or table register through AMDGPU register access helpers.
3. The caller isolates or updates fields by combining an address macro with this chunk's `_MASK` and `__SHIFT` macros, either directly or through token-pasting helpers such as `REG_SET_FIELD` and `REG_GET_FIELD`.
4. The caller writes the modified value back through the appropriate register access path.

Because all behavior is indirect, a wrong constant here would not add a local branch or call-site failure. It would silently make downstream register manipulation read or write the wrong bits.

## State And Data Semantics

This header owns no mutable software state. It describes hardware-visible state in SMU 7.0.1 registers and SMU-accessed tables:

- Clock/PLL state: DCLK, VCLK, ECLK, ACLK dividers and status bits; DFS bypass selectors; SPLL reset, power, divider, bypass, feedback, spread-spectrum, lock, and update controls; clock pin and ADFS bypass state.
- SMU communication state: indirect index/data windows, SMC message queues, response registers, message arguments, SYSCON reset/clock controls, SMC program counter, and scratch storage.
- GPIO/pad state: pad output/input/mask/enable bits, pin straps, interrupt pending/acknowledge/enable/type/polarity fields, external trigger configuration, receiver and pull controls.
- Fuse/strap/firmware state: RCU events, SMU miscellaneous fuses, SCLK VID fuses, GIO fuses, thermal straps, firmware revision/flags, SMU status, efuse, and input data registers.
- Dynamic power-management table state: hundreds of DPM table words for voltage, clock, power, thermal, activity, leakage, BAPM, CAC, NB P-state, and memory timing related values.
- Memory and register table state: MCARB DRAM timing table entries and MC register table address/data style fields.
- Fan/thermal state: fan table entries, thermal interrupt enables/status, thermal control/status, FDO controls, tachometer controls/status, and TMON0 diode/internal sensor data with `Z`, `VALID`, and `TEMP` fields.
- Power-management state: global/static PM enables, thermal protection, ACPI low-voltage flags, GPU counter fields, CNB slow/DPM controls, SCLK light sleep, clock force/request/off controls, dynamic PM, voltage update, and target/current profile indexes.
- Frequency transition voting state: the chunk begins `CG_FREQ_TRAN_VOTING_0`, mapping per-client throttling vote-enable bits from BIF/HDP/ROM/IH/PDMA through GRBM client 10 within this range.

The header does not encode reset values, legal enum values, write-one-to-clear behavior, access permissions, required sequencing, or reserved-bit preservation rules. Those semantics must come from the generated address/default headers, hardware documentation, and runtime users.

## Dependencies

- `sources/linux/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_d.h` is the matching address header for these field macros.
- Runtime consumers include `sources/linux/drivers/gpu/drm/amd/amdgpu/cik.c`, `uvd_v4_2.c`, `vce_v2_0.c`, `sources/linux/drivers/gpu/drm/amd/pm/powerplay/hwmgr/ci_baco.c`, and `sources/linux/drivers/gpu/drm/amd/pm/powerplay/smumgr/ci_smumgr.c`.
- Generic AMDGPU register helpers and bitfield helpers depend on the exact generated naming convention. Token-pasting helpers require the register token before `__` and the field token between `__` and `_MASK`/`__SHIFT` to match exactly.
- Sibling generated headers such as `smu_7_0_0_sh_mask.h`, `smu_7_1_0_sh_mask.h`, `smu_7_1_1_sh_mask.h`, `smu_7_1_2_sh_mask.h`, and `smu_7_1_3_sh_mask.h` define overlapping macro names for nearby ASIC generations. They are useful for comparison but are not interchangeable when a source file includes a specific SMU generation.
- Thermal mask headers under `include/asic_reg/thm/` contain related TMON field layouts for later thermal blocks; this chunk's TMON0 names are local to the SMU 7.0.1 register namespace.

## Risks And Invariants

- The main invariant is exact register-map fidelity. One incorrect mask or shift can corrupt clock, PLL, power, fan, thermal, GPIO, fuse, SMC mailbox, or DPM table programming while leaving the code syntactically valid.
- Every multi-bit field must keep its mask and shift paired. The requested chunk boundary splits one pair: `CG_FREQ_TRAN_VOTING_0__GRBM_10_FREQ_THROTTLING_VOTE_EN_MASK` appears at line 4535, while its `__SHIFT` appears on the next line outside the chunk.
- Macro spelling is part of the API. Renaming a generated register or field token breaks `REG_SET_FIELD`/`REG_GET_FIELD` style consumers even if numeric values remain unchanged.
- Full-width `0xffffffff` fields are common. Treating all fields as narrow packed fields can produce unnecessary masks/shifts but not field isolation mistakes; treating narrow fields as full-width would be unsafe.
- Reserved, spare, and undocumented fields are present. External code must preserve reserved bits unless the hardware contract explicitly allows writes.
- Many DPM, MCARB, MC register, PM fuse, and SMU PM status symbols differ only by numeric suffix. Copy/paste mistakes can compile and target a different table word.
- Sibling SMU generation headers share many macro names. Including multiple generation mask headers in one translation unit can cause macro redefinition conflicts or silently select the wrong generation if include ordering is changed.
- Power, thermal, and clock control fields often require sequencing and polling outside this header. The constants alone do not indicate safe order for SPLL changes, dynamic PM enables, fan/tachometer programming, thermal interrupt handling, or SMC message transactions.

## Unresolved Cross-Chunk References

- The include guard closes after line 4535; the matching `#endif` is outside this requested range.
- `CG_FREQ_TRAN_VOTING_0` is incomplete in this chunk. Lines after 4535 contain the missing `GRBM_10` shift, further GRBM vote bits, the RLC vote bit, and then `CG_FREQ_TRAN_VOTING_1`.
- Later chunks contain additional power-management, throttling, voting, and other SMU 7.0.1 field groups not visible here, so this report cannot claim the header's macro surface is complete.
- Register addresses are not defined here and must be resolved from `smu_7_0_1_d.h`.
- Runtime behavior for SMC messaging, DPM table interpretation, thermal/fan control, fuse handling, PLL programming, and frequency transition voting must be resolved in the AMDGPU/PowerPlay call sites and hardware specifications.
