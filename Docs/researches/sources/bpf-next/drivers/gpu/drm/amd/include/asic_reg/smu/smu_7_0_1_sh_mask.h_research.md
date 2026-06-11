# Research: sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h

This per-file research document was synthesized from completed oversized-file chunk reports.
Source path: `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`
Chunk count: 2

## Chunk Map

| Order | Bytes | Chunk report |
| --- | --- | --- |
| 1 | 0-262144 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h/chunk-e0c3ed478863-00001-of-00002_research.md` |
| 2 | 262144-320854 | `Docs/researches/chunks/sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h/chunk-e0c3ed478863-00002-of-00002_research.md` |

## Merged Chunk Research

### Chunk 1: `chunk-e0c3ed478863-00001-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`

**Purpose:** Auto-generated or register-documentation-style C header for AMD SMU 7.0.1 bitfield masks and shifts. It provides `#define` constants used to extract, compose, or update fields in SMU, clock, PLL, thermal, power-management, DPM, GPIO, fuse, firmware, and memory-controller-related registers.

**Important symbols/configuration:** The file is guarded by `SMU_7_0_1_SH_MASK_H`. Every visible symbol follows the pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. Major visible groups include `CG_*` clock/PLL controls, `SMC_*` indirect access and mailbox registers, `DPM_TABLE_*` packed power-state table fields, `MCARB_DRAM_TIMING_TABLE_*`, `MC_REGISTERS_TABLE_*`, `FAN_TABLE_*`, `SOFT_REGISTERS_TABLE_*`, `PM_FUSES_*`, `SMU_PM_STATUS_*`, thermal registers such as `CG_THERMAL_*`, and power-management registers such as `GENERAL_PWRMGT`, `SCLK_PWRMGT_CNTL`, and `TARGET_AND_CURRENT_PROFILE_INDEX`.

**Dependencies:** This chunk has no includes and no functions. It depends only on C preprocessing. Consumers must combine these masks/shifts with separately defined register addresses and MMIO/SMC access helpers not visible here.

**Integration role:** This is ABI/binary-tooling-relevant hardware metadata: the constants encode the hardware layout of packed 32-bit registers and firmware/DPM tables. Driver code can use these definitions to avoid hard-coded bit arithmetic when programming GPU clocks, voltage/DPM levels, thermal limits, fan control, SMU messages, fuses, and status polling.

**Risks:** Incorrect mask/shift values can cause writes to the wrong hardware bits, which is high-risk for power, clock, thermal, and firmware control paths. Many fields are full-width `0xffffffff`, while others pack several fields into one register, so users must preserve unrelated bits during read-modify-write. The provided chunk ends mid-definition at `CG_FREQ_TRAN_VOTING_0__GRBM_10_FREQ_THROTTLING_VOTE_EN_MASK`, so this is only a partial view and the closing guard/remaining constants are not visible.

**Study notes:** Treat this file as declarative register layout, not executable logic. Useful reading strategy is to group by prefix: `DPM_TABLE_*` models firmware power tables, `SMC_*` models firmware communication/indirect access, `CG_*` models clocks/thermal/fan controls, and `PM_FUSES_*`/`CC_*FUSES` describe fuse-derived capability/configuration bits. When auditing callers, check that masks are shifted consistently and that writes do not clobber packed neighboring fields.

### Chunk 2: `chunk-e0c3ed478863-00002-of-00002`

## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/smu/smu_7_0_1_sh_mask.h`

This chunk is the tail of an AMD SMU 7.0.1 ASIC register bitfield mask/shift header. It contains only preprocessor constants: no functions, structs, or runtime logic. The file’s role is to provide symbolic masks and bit offsets for SMU-related MMIO register fields used elsewhere by AMD GPU driver code.

Important symbol groups visible here:

- `CG_FREQ_TRAN_VOTING_0` through `CG_FREQ_TRAN_VOTING_7`: repeated vote-enable bitfields for frequency throttling across blocks such as `BIF`, `HDP`, `ROM`, `IH_SEM`, `PDMA`, `DRM`, `IDCT`, `ACP`, `SDMA`, `UVD`, `VCE`, `DC_AZ`, `SAM`, `AVP`, `GRBM_0..15`, and `RLC`.
- `PLL_TEST_CNTL`: PLL test source/reference selection, reset, reference count, and test count fields.
- `CG_STATIC_SCREEN_PARAMETER`, `CG_DISPLAY_GAP_CNTL`, `CG_DISPLAY_GAP_CNTL2`, `CG_ULV_PARAMETER`: clock/display power-management timing and threshold fields.
- `SCLK_DEEP_SLEEP_CNTL*` and `LCLK_DEEP_SLEEP_CNTL*`: deep-sleep control, divider, hysteresis, enable, and busy-mask fields for SCLK/LCLK domains.
- `TARGET_AND_CURRENT_PROFILE_INDEX_1`: packed current/target indices for `VDDCI`, `MVDD`, `VDDC`, and PCIe profile states.
- `LCAC_*`: threshold/block/signal/override fields for LCAC monitored blocks such as `SX0`, `MC0..MC3`, and `CPL`.
- `ROM_*`: ROM indirect access, ROM control/status, software command/data windows, and ROM data buffer fields.
- `CURRENT_PG_STATUS`: visible power-gating status bits for `VCE` and `UVD`.
- `SMC_SYSCON_MISC_CNTL__pre_fetcher_en`: prefetcher enable bit.

Dependencies are purely textual C preprocessor use. Consumers need the corresponding register address header and helper macros/functions that combine `*_MASK` and `*__SHIFT` values for read-modify-write operations.

Integration role: this header is ABI/hardware-contract sensitive. These constants encode the bit layout expected by SMU 7.0.1 hardware; driver code can use them to program power management, clock gating, deep sleep, ROM access, and throttling behavior without hard-coded literals.

Risks:

- Incorrect masks or shifts can silently write wrong hardware bits, affecting clocks, power states, ROM access, or display timing.
- Many names include repeated `MASK_MASK` patterns, e.g. `SCLK_DEEP_SLEEP_CNTL__SMU_BUSY_MASK_MASK`; this appears intentional naming from register-field names, but it is easy to misuse or “clean up” incorrectly.
- The `CG_FREQ_TRAN_VOTING_*` groups are highly repetitive; copy/paste or generation errors would be hard to spot without comparing against the ASIC register specification.
- This chunk ends with `#endif`, so edits must preserve the include guard structure defined earlier in the file.

Study notes: treat this as generated or specification-derived register metadata. The main thing to learn is the naming convention: `REGISTER__FIELD_MASK` gives the raw bitmask, and `REGISTER__FIELD__SHIFT` gives the lsb position. When tracing behavior, search for these symbols in driver code to find the actual register programming paths rather than expecting logic in this file.
