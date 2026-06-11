## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_2_0_0_sh_mask.h`

Partial view of an AMD DCN 2.0 register-mask header. This file’s role is purely declarative: it encodes bitfield `__SHIFT` and `_MASK` constants for MMIO registers so display driver code can pack/unpack hardware register values without hardcoding literals. This chunk is centered on DC GPIO/AUX/HPD control, UNIPHY reserved macro-control space, DSC encoder blocks (`DSC_TOP*`, `DSCCIF*`, `DSCC*`), and DSC perfmon instances (`DC_PERFMON21/22`).

Important symbols and configuration:
- GPIO/HPD/power-sequencing fields:
  - `DC_GPIO_HPD_EN`, `DC_GPIO_HPD_Y` for hotplug detect enables/state.
  - `DC_GPIO_PWRSEQ_*` for BLON/DIGON/ENA_BL/VSYNC/HSYNC pad mask, active state, enable, and sampled state.
  - `DC_GPIO_PAD_STRENGTH_{1,2}` for drive-strength tuning.
  - `DC_GPIO_RXEN`, `DC_GPIO_PULLUPEN`, `DC_GPIO_TX12_EN` for pad direction/pullup/transmit-path enables.
- AUX/I2C/PHY tuning:
  - `PHY_AUX_CNTL` and `DC_GPIO_AUX_CTRL_{0..5}` expose slew, spike reject, comparator select, hysteresis, DP lane swap, voltage swing, I2C mode, and power-good bits (`AUXI2C_PAD_ALL_PWR_OK`).
  - The naming strongly suggests these constants are used to configure DisplayPort AUX and DDC/I2C electrical behavior per PHY/pad.
- UNIPHY reserved blocks:
  - `DCIO_UNIPHY{0..6}_UNIPHY_MACRO_CNTL_RESERVED{0..47}` are full-width `0xFFFFFFFF` fields, indicating raw reserved register coverage rather than semantic bitfields.
- DSC blocks:
  - `DSC_TOP{0,1}_*` control block clocking/debug muxes.
  - `DSCCIF{0,1}_CONFIG*` defines input interface format, BPC, dimensions, underflow flags.
  - `DSCC{0,1}_CONFIG*`, `PPS_CONFIG0..22`, `MEM_POWER_CONTROL`, error counters, fullness monitors, and debug bus rotation cover the Display Stream Compression encoder programming model, especially PPS parameterization and telemetry.
- DSC perfmon:
  - `DC_PERFMON21_*` and `DC_PERFMON22_*` define performance-counter selection, run/stop controls, interrupt status/ack, and readback fields for DSC-related monitoring.

Dependencies and integration role:
- This header depends on companion code that knows register addresses; this file only supplies bit layout metadata.
- Consumers are likely low-level DRM/AMD display routines that compose register values with these masks/shifts during AUX pad bring-up, HPD handling, panel power sequencing, DSC enablement, and perf/debug instrumentation.
- Because the constants map directly to ASIC register format, they are hardware-interface critical: mistakes here propagate into incorrect MMIO programming rather than ordinary logic bugs.

Risks:
- The chunk begins mid-definition (`HPD1_SEL0_MASK` appears truncated), so nearby context may define paired fields not visible here.
- The file is highly repetitive and instance-indexed (`0/1` DSC, `0..6` UNIPHY, `1..6` AUX/DDC), which raises copy/paste or generation-drift risk if one instance diverges.
- Reserved-register macros expose raw writable bit ranges; accidental use by driver code would be dangerous because semantics are intentionally unspecified here.
- DSC PPS fields are dense and parameter-heavy; incorrect mask/shift use can silently misprogram compression behavior, underflow handling, or slice geometry.

Study notes:
- Read this as a hardware schema, not executable logic.
- The visible organization is by address block comment, which is the best way to map symbols back to hardware submodules.
- For understanding call sites, track families rather than individual macros: GPIO/HPD, AUX/I2C PHY tuning, UNIPHY, DSC top/interface/core, then perfmon.
- The `__SHIFT` + `_MASK` pairing is consistent throughout, so any register write helper in surrounding code likely expects exactly this naming convention.
