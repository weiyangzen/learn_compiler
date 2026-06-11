# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h/chunk-a30f048a6f6a-00001-of-00002_research.md` |
| 2 | 262144-342093 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h/chunk-a30f048a6f6a-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-a30f048a6f6a-00001-of-00002`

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

### Chunk 2: `chunk-a30f048a6f6a-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_1_2_sh_mask.h`

Partial view of an AMDGPU SMU ASIC register bitfield mask header. This chunk contains C preprocessor `#define`s for register field masks and shifts, used by driver code to extract or compose hardware register values for SMU 7.1.2 power, thermal, clock, ROM, and gating controls.

Important symbols/configuration:
- Thermal monitor data fields for `THM_TMON1_RDIL5_DATA` through `THM_TMON1_RDIL15_DATA`, `THM_TMON1_RDIR0_DATA` through `RDIR15`, and internal monitor data:
  - `Z_MASK` / `Z__SHIFT`
  - `VALID_MASK` / `VALID__SHIFT`
  - `TEMP_MASK` / `TEMP__SHIFT`
- Thermal debug/status fields:
  - `THM_TMON{0,1}_DEBUG__DEBUG_RDI`
  - `THM_TMON{0,1}_STATUS__CURRENT_RDI`
  - `MEAS_DONE`
- General power management:
  - `GENERAL_PWRMGT__GLOBAL_PWRMGT_EN`
  - `STATIC_PM_EN`
  - `THERMAL_PROTECTION_DIS`
  - `VOLT_PWRMGT_EN`
  - ACPI low-voltage and GPU counter controls
- Clock/power state control:
  - `CNB_PWRMGT_CNTL`
  - `SCLK_PWRMGT_CNTL`
  - `TARGET_AND_CURRENT_PROFILE_INDEX`
  - `TARGET_AND_CURRENT_PROFILE_INDEX_1`
  - `SCLK_MIN_DIV`
- Frequency throttling votes:
  - `CG_FREQ_TRAN_VOTING_0` through `_7`
  - repeated enable bits for `BIF`, `HDP`, `ROM`, `IH_SEM`, `PDMA`, `DRM`, `IDCT`, `ACP`, `SDMA`, `UVD`, `VCE`, `DC_AZ`, `SAM`, `AVP`, `GRBM_0..15`, and `RLC`
- Deep sleep controls:
  - `SCLK_DEEP_SLEEP_CNTL`, `CNTL2`, `CNTL3`, `MISC_CNTL`
  - `LCLK_DEEP_SLEEP_CNTL`, `CNTL2`
  - many fields are named `*_MASK_MASK`, meaning the field itself is a hardware “mask” bit and the generated macro suffix also adds `_MASK`
- Display/idle/power timer controls:
  - `CG_STATIC_SCREEN_PARAMETER`
  - `CG_DISPLAY_GAP_CNTL`
  - `PWR_DISP_TIMER*_CONTROL`
  - `VDDGFX_IDLE_*`
- LCAC monitor/control blocks:
  - `LCAC_MC0_CNTL` through `LCAC_MC3_CNTL`
  - `LCAC_CPL_CNTL`
  - each has enable, threshold, block ID, signal ID, override select, and override value fields
- ROM/SMC indirect access and ROM software command registers:
  - `ROM_SMC_IND_INDEX`, `ROM_SMC_IND_DATA`
  - `ROM_CNTL`, `ROM_STATUS`
  - `ROM_INDEX`, `ROM_DATA`, `ROM_START`
  - `ROM_SW_CNTL`, `ROM_SW_STATUS`, `ROM_SW_COMMAND`
  - `ROM_SW_DATA_1` through `ROM_SW_DATA_64`
- Final visible power-gating status bits:
  - `CURRENT_PG_STATUS__VCE_PG_STATUS_MASK`
  - `CURRENT_PG_STATUS__UVD_PG_STATUS_MASK`

Dependencies and integration role:
- This is a pure macro header: no functions, structs, includes, or runtime logic are visible in the chunk.
- It is intended to be consumed by AMD DRM/AMDGPU SMU code alongside corresponding register offset headers. Callers likely combine these masks/shifts with register read/write helpers, but those helpers are not visible here.
- The header ends with `#endif /* SMU_7_1_2_SH_MASK_H */`, confirming it is guarded elsewhere in the unavailable portion.

Risks:
- The chunk starts mid-token with `_DATA__Z__SHIFT 0x0`, so the first visible line is incomplete and cannot be safely interpreted alone.
- These constants directly encode hardware ABI/register layout. Incorrect values can cause bad register programming, broken power management, incorrect thermal readings, or unsafe throttling behavior.
- Repeated generated patterns increase copy/paste or generation-risk surface; small inconsistencies in mask/shift pairs would be hard to notice manually.
- `*_MASK_MASK` names are awkward but meaningful; consumers should not “clean them up” without checking generated naming conventions and existing call sites.

Study notes:
- Treat this file as generated or specification-derived hardware metadata.
- For field extraction, the expected idiom is conceptually `(reg & FIELD_MASK) >> FIELD__SHIFT`; for insertion, shift then mask.
- The large repeated `CG_FREQ_TRAN_VOTING_N` blocks suggest multiple voting registers with identical bit layouts.
- Thermal monitor data fields consistently use low bits for `Z`, bit `0xb` for validity, and bits starting at `0xc` for temperature in the visible section.
