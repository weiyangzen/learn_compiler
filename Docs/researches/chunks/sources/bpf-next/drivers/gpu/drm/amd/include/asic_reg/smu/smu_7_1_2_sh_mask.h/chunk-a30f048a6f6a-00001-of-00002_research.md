## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`

Partial C header defining bit masks and shift constants for AMD `SMU_7_1_2` registers. It has only preprocessor symbols, no executable logic, structs, functions, or includes. The visible file starts with an MIT-style AMD copyright/license block and an include guard `SMU_7_1_2_SH_MASK_H`.

Important symbols are consistently named as:

- `<REGISTER>__<FIELD>_MASK`
- `<REGISTER>__<FIELD>__SHIFT`

These encode 32-bit register field layouts for use by driver code that reads, writes, packs, or extracts hardware register values. Many full-register fields use `0xffffffff` with shift `0x0`; packed fields use masks such as `0xff00`, `0xffff0000`, or single-bit masks.

Major visible register groups:

- Clock/PLL control: `CG_DCLK_CNTL`, `CG_VCLK_CNTL`, `CG_ECLK_CNTL`, `CG_ACLK_CNTL`, `CG_SPLL_FUNC_CNTL*`, `SPLL_CNTL_MODE`, spread-spectrum controls, DFS bypass controls.
- SMU/SMC indirect access and messaging: `SMC_IND_INDEX*`, `SMC_IND_DATA*`, `SMU_IND_INDEX*`, `SMU_SMC_IND_*`, `SMC_MESSAGE_*`, `SMC_RESP_*`, `SMC_MSG_ARG_*`, `SMC_IND_ACCESS_CNTL`.
- Reset, firmware, status, and fuse fields: `SMC_SYSCON_*`, `RCU_*`, `CC_*_FUSES`, `SMU_STATUS`, `SMU_FIRMWARE`, `SMU_INPUT_DATA`, `FIRMWARE_FLAGS`.
- Power-management/DPM tables: large sequential `DPM_TABLE_*` definitions covering graphics, memory, PCIe link, UVD, VCE, ACP, SAMU, voltage tables, BAPM, ULV, SMIO, thermal limits, boot levels, clock stretcher data.
- Memory-controller tables: `MCARB_DRAM_TIMING_TABLE_*` and `MC_REGISTERS_TABLE_*`.
- Fan/thermal monitoring: `FAN_TABLE_*`, `CG_THERMAL_*`, `CG_FDO_CTRL*`, `CG_TACH_*`, `CC_THM_STRAPS0`, `THM_TMON*`.
- PM fuse calibration: `PM_FUSES_*`, including SVI load-line, TDC, LPML, fuzzy fan, and leakage fields.
- SMU PM status window: `SMU_PM_STATUS_0` through `SMU_PM_STATUS_127`, all full-width `DATA` fields.

Dependencies are implicit: this header is intended to be included by AMD DRM/SMU driver code alongside matching register-offset headers. It provides field metadata only; register addresses, MMIO helpers, and read-modify-write macros must come from other files not visible here.

Integration role is ABI/hardware-description oriented. These constants form the contract between C driver code and the SMU 7.1.2 hardware register layout. Any consumer likely combines a field value with `<< __SHIFT`, masks with `_MASK`, and writes through GPU register accessors.

Risks:

- Off-by-one or stale mask/shift values can silently program the wrong hardware bits.
- Repeated generated patterns make manual edits risky; changes should be generated or cross-checked against hardware docs.
- Full-width `0xffffffff` fields require unsigned 32-bit handling to avoid sign-extension or type-width issues in callers.
- The chunk is incomplete and ends mid-symbol at `THM_TMON1_RDIL5`; later fields, the closing include guard, and possible remaining thermal definitions are not visible.

Study notes: treat this as generated register documentation, not hand-authored logic. To understand behavior, pair it with code that uses symbols like `CG_SPLL_FUNC_CNTL__SPLL_RESET_MASK`, `FEATURE_STATUS__*_ON_MASK`, `DPM_TABLE_*`, and `CG_THERMAL_*`; this file alone describes layout, not sequencing or policy.
