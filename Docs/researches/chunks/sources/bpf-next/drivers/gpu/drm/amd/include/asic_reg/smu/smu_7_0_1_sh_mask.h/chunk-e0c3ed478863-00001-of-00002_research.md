## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`

**Purpose:** Auto-generated or register-documentation-style C header for AMD SMU 7.0.1 bitfield masks and shifts. It provides `#define` constants used to extract, compose, or update fields in SMU, clock, PLL, thermal, power-management, DPM, GPIO, fuse, firmware, and memory-controller-related registers.

**Important symbols/configuration:** The file is guarded by `SMU_7_0_1_SH_MASK_H`. Every visible symbol follows the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Major visible groups include `CG_*` clock/PLL controls, `SMC_*` indirect access and mailbox registers, `DPM_TABLE_*` packed power-state table fields, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `FAN_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `PM_FUSES_*`, `SMU_PM_STATUS_*`, thermal registers such as `CG_THERMAL_*`, and power-management registers such as `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, and `TARGET_AND_CURRENT_PROFILE_INDEX`.

**Dependencies:** This chunk has no includes and no functions. It depends only on C preprocessing. Consumers must combine these masks/shifts with separately defined register addresses and MMIO/SMC access helpers not visible here.

**Integration role:** This is ABI/binary-tooling-relevant hardware metadata: the constants encode the hardware layout of packed 32-bit registers and firmware/DPM tables. Driver code can use these definitions to avoid hard-coded bit arithmetic when programming GPU clocks, voltage/DPM levels, thermal limits, fan control, SMU messages, fuses, and status polling.

**Risks:** Incorrect mask/shift values can cause writes to the wrong hardware bits, which is high-risk for power, clock, thermal, and firmware control paths. Many fields are full-width `0xffffffff`, while others pack several fields into one register, so users must preserve unrelated bits during read-modify-write. The provided chunk ends mid-definition at `CG_FREQ_TRAN_VOTING_0__GRBM_10_FREQ_THROTTLING_VOTE_EN_MASK`, so this is only a partial view and the closing guard/remaining constants are not visible.

**Study notes:** Treat this file as declarative register layout, not executable logic. Useful reading strategy is to group by prefix: `DPM_TABLE_*` models firmware power tables, `SMC_*` models firmware communication/indirect access, `CG_*` models clocks/thermal/fan controls, and `PM_FUSES_*`/`CC_*FUSES` describe fuse-derived capability/configuration bits. When auditing callers, check that masks are shifted consistently and that writes do not clobber packed neighboring fields.
