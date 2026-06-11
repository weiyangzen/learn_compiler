## `sources/bpf-next/drivers/gpu/drm/amd/include/asic_reg/dcn/dcn_4_1_0_sh_mask.h`

This chunk is a generated-style AMD DCN 4.1.0 register bitfield header. It defines `#define` constants for register field shifts and masks, not executable logic. The visible range covers display stream compression blocks, display clock/debug controls, PHY mux selection, DisplayPort AUX engines, and hot-plug-detect state/control fields.

Important symbol families:

- `DSCC{1,2,3}_*`: DSC compressor configuration, interrupt enable/status/clear, PPS programming, memory power state, error counters, and fullness counters. `DSCC*_DSCC_PPS_CONFIG0..22` map Display Stream Compression PPS fields such as DSC version, bits per pixel/component, picture/slice dimensions, BPG offsets, RC thresholds, QP ranges, and chunk size.
- `DSCCIF{0,1,2,3}_DSCCIF_CONFIG0`: input pixel format, bits per component, and double-buffer update pending fields for the DSCC interface.
- `DSC_TOP{0,1,2,3}_DSC_TOP_CONTROL`: DSC clock enable and clock-gating controls, including `DSC_CLOCK_EN`, `DSC_DISPCLK_R_GATE_DIS`, `DSC_DSCCLK_R_GATE_DIS`, and dynamic clock-gate enable.
- `DCOH_TOP_CLOCK_CONTROL`: DCOH display/ref clock gate controls and fine-grain clock-gating repeat disable.
- `PHY_MUX{0,1,2,3}_*`: encoder type selection, HPO HDMI/DP encoder selection, and port type.
- `DP_AUX{0,1,2,3}_*`: AUX enable/reset, software transaction control/status/data, link-service status/data, arbitration, interrupts, DPHY TX/RX timing/status, and PHY wake controls.
- `HPD0_*` and start of `HPD1_*`: HPD interrupt status/control, connection timers, fast-train delay, toggle filtering, sense bits, and RX interrupt fields.

Dependencies are purely preprocessor-level. Consumers must combine these masks/shifts with register address definitions from companion headers and AMD DRM register access helpers/macros. The constants assume 32-bit register fields; masks use `L` suffix hex literals.

Integration role: this header supplies ABI-relevant hardware register layout metadata for the AMDGPU DC display stack. Driver code can set or extract fields consistently across repeated hardware instances by using the per-instance prefixes, e.g. `DP_AUX2_AUX_SW_STATUS__AUX_SW_RX_TIMEOUT_MASK` or `DSCC3_DSCC_PPS_CONFIG15__RANGE_BPG_OFFSET0__SHIFT`.

Risks and gotchas:

- The chunk starts mid-definition (`SHIFT 0x0`) and ends mid-`HPD1` macro, so file guards, includes, address definitions, and full HPD1+ coverage are not visible.
- Many blocks are repeated by instance number; copy/paste or generation mistakes would be hard to spot manually.
- Some fields intentionally alias the same shift/mask, such as `AUX_SW_USE_AUX_REG_REQ` and `AUX_SW_PENDING_USE_AUX_REG_REQ`; users must understand whether a field is write/request or read/status in the hardware spec.
- Status/clear fields share registers but occupy different bit ranges, so read-modify-write code must avoid accidentally clearing latched interrupt bits.
- PPS fields are tightly packed; incorrect shift/mask pairing could silently corrupt DSC configuration and display link behavior.

Study notes: read this as a hardware map, not as C behavior. Group by address block comment first, then by instance suffix. For DSC, the key conceptual flow is top clock enable -> DSCCIF input format -> DSCC PPS/config registers -> interrupt/status/error counters. For DP AUX/HPD, focus on control, arbitration, transaction status, data index/data fields, and interrupt acknowledgment masks.
