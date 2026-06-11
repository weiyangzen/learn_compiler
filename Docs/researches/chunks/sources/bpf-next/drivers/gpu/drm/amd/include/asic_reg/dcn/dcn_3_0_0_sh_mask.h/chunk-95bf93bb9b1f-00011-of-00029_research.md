## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_3_0_0_sh_mask.h`

Partial-view notes: this chunk is a generated bitfield-mask header for AMD DCN 3.0 display registers. It contains no executable logic, only `#define` constants that describe register field `__SHIFT` and `__MASK` values. The visible slice is centered on DPP/color-pipeline blocks and repeated per-instance register banks.

**Purpose**
This header gives driver code the ABI-stable bit positions needed to compose and decode MMIO register values. The visible content covers:
- `CM4_*` and `CM5_*`: color-management blocks for DPP instances 4 and 5.
- `DC_PERFMON16_*`: display performance monitor/counter programming.
- `DPP_TOP5_*`: DPP top-level clock/reset/CRC control.
- `CNVC_CFG5_*` and `CNVC_CUR5_*`: input pixel-format conversion and cursor control.
- `DSCL5_*`: scaler, line-buffer, overscan, and output-buffer controls.

**Important symbols/configuration**
The macros follow a strict naming pattern: `REGISTER__FIELD__SHIFT` and `REGISTER__FIELD__MASK`. The main visible families are:
- Color pipeline LUT/PWL programming:
  - `CM[45]_CM_GAMCOR_*`, `CM[45]_CM_BLNDGAM_*`, `CM[45]_CM_SHAPER_*`, `CM4_CM_3DLUT_*`.
  - Repeated `RAMA`/`RAMB` regions, start/base/slope/end controls, LUT indices/data, and write-enable controls.
  - Region tables are packed two regions per register, e.g. `...REGION_0_1`, `...REGION_2_3`, up to `...REGION_32_33`.
- Power management/state:
  - `CM4_CM_MEM_PWR_CTRL`, `CM4_CM_MEM_PWR_CTRL2`, `CM4_CM_MEM_PWR_STATUS`, `CM4_CM_MEM_PWR_STATUS2`.
  - `CM5_CM_MEM_PWR_CTRL`, `CM5_CM_MEM_PWR_STATUS`.
  - `DSCL5_DSCL_MEM_PWR_CTRL`, `DSCL5_DSCL_MEM_PWR_STATUS`, `DSCL5_OBUF_MEM_PWR_CTRL`.
- Update/bypass/current-mode state:
  - `CM5_CM_CONTROL__CM_UPDATE_PENDING`.
  - `CNVC_CFG5_FORMAT_CONTROL__CNVC_UPDATE_PENDING`.
  - `DSCL5_DSCL_UPDATE__SCL_UPDATE_PENDING`.
  - Many mode registers expose both requested mode and `*_CURRENT`.
- Performance monitoring:
  - `DC_PERFMON16_PERFCOUNTER_CNTL*`, `STATE`, `PERFMON_CNTL*`, interrupt status/ack fields, high/low counter value registers.
- DPP data-path setup:
  - `DPP_TOP5_DPP_CONTROL`, `DPP_TOP5_DPP_SOFT_RESET`, CRC registers.
  - `CNVC_CFG5_*` for surface format, expansion, bypass, color keying, pre-CSC, pre-degamma/realpha.
  - `DSCL5_*` for tap selection, scale ratios/init values, memory partitioning, recout/MPC sizes, black color, overscan.

**Dependencies and integration role**
No includes or helper macros are visible here; this file is a leaf data source. In practice it depends on:
- Register offset/address headers for the corresponding registers.
- Driver register-access helpers that use these masks/shifts to pack field values into MMIO writes.
- DPP/DCN pipeline code that sequences format conversion, CSC, gamma/shaper/3DLUT programming, scaling, and perf instrumentation.

The `addressBlock:` comments are useful map points: they partition the header into hardware sub-blocks and show which DPP instance a register family belongs to.

**Risks**
- High copy/paste risk: the file contains large repeated tables across `CM4`/`CM5`, `RAMA`/`RAMB`, and color channels. A single wrong suffix or instance number would silently target the wrong hardware field.
- Width/packing mistakes are easy: many fields use non-byte-aligned widths such as 9-bit LUT offsets, 3-bit segment counts, 18-bit/19-bit fixed-point values, and split 16/16 packed fields.
- Sequencing matters but is not enforced here: update-pending/current-state bits imply consumers must wait for hardware state transitions.
- Power-control fields are mixed with functional controls; programming LUTs or scaler RAM while memory is gated would be a likely integration bug.
- This chunk ends mid-definition (`CM5_CM_SHAPER_RAMA_END_CNTL_G`), so any review of the `CM5` shaper block is incomplete.

**Study notes**
- Treat this as generated hardware metadata, not hand-authored logic.
- Start from the register family prefixes:
  - `CM*` = color management.
  - `CNVC*` = format/color conversion.
  - `DSCL*` = scaler.
  - `DPP_TOP*` = top-level DPP control.
  - `DC_PERFMON*` = perf counters.
- Read `RAMA/RAMB` as separate LUT/PWL RAM banks.
- Read `REGION_n_m` registers as compressed descriptors for adjacent PWL regions: LUT offset plus segment count for two regions per 32-bit register.
- When studying consumers, look for code that combines these as `(value << SHIFT) & MASK`; that is the primary contract this header provides.
