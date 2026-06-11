## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dce/dce_10_0_sh_mask.h` (chunk 1/5)

**Purpose:** Partial view of a generated/maintained AMD DCE 10.0 register bitfield header. It supplies preprocessor constants for MMIO register field extraction/insertion, using the standard pattern `REGISTER__FIELD_MASK` and `REGISTER__FIELD__SHIFT`. This is data-definition code, not executable logic.

**Important symbols/configuration visible in this chunk:**
- **Power gating / PGFSM:** `PIPE[0-5]_PG_*`, `DC_PGFSM_*`, `DC_PGCNTL_STATUS_REG_*` describe per-pipe power-force, gate, FSM status, and DC power-gating control.
- **Backlight / ABM:** `BL1_PWM_*`, `DC_ABM1_*`, `ABM_TEST_DEBUG_*` cover adaptive backlight management, histogram/luma stats, sample rates, ACE thresholds/slopes, register locks, and debug paths.
- **CRTC / timing engine:** Large block of `CRTC_*` fields defines horizontal/vertical totals, blank/sync timing, stereo/3D, snapshots, test patterns, CRC windows, interrupts, double-buffering, update locks, and timing-sync/GSL logic.
- **DAC / analog output:** `DAC_*` fields control source selection, CRC, autodetect, force output, powerdown, comparator, FIFO status, and debug.
- **Perf counters / perf monitor:** `PERFCOUNTER_*`, `PERFMON_*` define event selection, counter state, interrupts, and readback.
- **Clock generation / DCCG:** `REFCLK_CNTL`, `DPREFCLK_CNTL`, `DCCG_*`, `DISPCLK_*`, `DENTIST_DISPCLK_CNTL`, `PIXCLK*_RESYNC_CNTL`, `CRTC*_PIXEL_RATE_CNTL`, `DP_DTO*`, `DCCG_AUDIO_DTO*` describe clock gating, resets, divisors, DTOs, perf monitoring, and frequency ramping.
- **Display memory/fabric interfaces:** `DMIF_*`, `MCIF_*`, `DCI_*`, `RBBMIF_*` cover arbitration, VMID routing, urgency overrides, buffer allocation, underflow/NACK status, memory power control, and soft reset.
- **Output PHY / links / GPIO:** `UNIPHY[A-G]_*`, `UNIPHY_IMPCAL_*`, `AUX[P/N]_IMPCAL`, `DCIO_*`, `DC_GPIO_*`, `PHY_AUX_CNTL`, `DVO_*`, `LVTMA_*` define lane polarity/xbar, impedance calibration, link enable, AUX/DDC/HPD pads, GPIO muxing, DVO drive strength, and LVTM power sequencing.

**Dependencies and integration role:**
- Header-only, with only an include guard visible. No functions or types.
- Meant to pair with register-address headers for the same ASIC family; driver code combines these masks/shifts with MMIO read/write helpers and field-pack/extract idioms.
- This file is effectively part of the hardware programming interface for the AMD display engine. Incorrect values here would corrupt register programming across DRM display, power, timing, and PHY paths.

**Risks:**
- No type safety or semantic validation: callers can mix unrelated fields/registers.
- Heavy repetition across pipes/CRTCs/links invites copy/paste or generation errors that are hard to spot in review.
- Many `*_LOCK`, `*_UPDATE_PENDING`, power-state, and calibration fields are sequencing-sensitive; misuse in driver code can cause display hangs, link failures, or silent misconfiguration.
- `*_RESERVED*` macros expose raw vendor-reserved fields; touching them outside vetted code is high-risk.
- This chunk ends mid-definition (`UNIPHY_MACRO...`), so any conclusions apply only to the visible portion.

**Study notes:**
- Treat this as a register schema: names encode subsystem, register, field, and operation width.
- Common usage pattern is `(value & MASK) >> SHIFT` for reads and `(field << SHIFT) & MASK` for writes.
- Grouping is by hardware block, so it is useful to read alongside the corresponding display pipeline code paths: power gating, ABM/backlight, CRTC timing, clock generation, memory fetch/arbitration, then output PHY/GPIO.
- Repeated families such as `PIPEn`, `CRTCn`, `DP_DTOn`, `UNIPHY[A-G]`, `DC_GPIO_DDCn` reflect per-instance register layouts and are useful anchors when mapping driver code to hardware blocks.
