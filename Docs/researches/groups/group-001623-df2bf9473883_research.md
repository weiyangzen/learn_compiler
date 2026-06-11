## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_helper.c`
Purpose: core DRM DisplayPort helper implementation for AUX/DPCD access, link training state parsing, sink/branch capability discovery, MST payload control, I2C-over-AUX bridging, DSC/PSR/SDP utilities, LTTPR handling, PCON HDMI protocol-converter helpers, and eDP AUX backlight support. It is an exported utility layer for DP-capable DRM drivers rather than a hardware driver itself.

Important symbols/configuration:
- Low-level status parsers: `dp_link_status()`, `dp_get_lane_status()`, exported checks like `drm_dp_channel_eq_ok()`, `drm_dp_clock_recovery_ok()`, 128b/132b status helpers, and delay calculators `drm_dp_read_clock_recovery_delay()` / `drm_dp_read_channel_eq_delay()`.
- AUX/DPCD path: `drm_dp_dpcd_access()` is the central native AUX retry loop under `aux->hw_mutex`, with power-state short-circuiting via `aux->powered_down`; higher-level APIs include `drm_dp_dpcd_read()`, `drm_dp_dpcd_write()`, capability readers, power control, sink count, and downstream-port inspection.
- I2C-over-AUX path: `drm_dp_i2c_do_msg()`, `drm_dp_i2c_drain_msg()`, `drm_dp_i2c_xfer()`, adapter ops, retry sizing, and module params `dp_aux_i2c_speed_khz` / `dp_aux_i2c_transfer_size`.
- Registration/lifecycle: `drm_dp_aux_init()`, `drm_dp_aux_register()`, `drm_dp_aux_unregister()`, remote AUX init, CRC capture worker, and lock ops bridging AUX to Linux I2C core.
- Capability/format helpers: downstream type/clock/bpc queries, DSC slice/throughput helpers, VSC/Adaptive Sync SDP logging/packing, LTTPR capability readers and init, quirk matching via `dpcd_quirk_list`, and link bandwidth math (`drm_dp_bw_overhead()`, `drm_dp_max_dprx_data_rate()`).
- eDP backlight: `drm_edp_backlight_init()/enable()/disable()/set_level()` plus optional `CONFIG_BACKLIGHT_CLASS_DEVICE` integration through `drm_panel_dp_aux_backlight()` and local `struct dp_aux_backlight`.

Dependencies and integration role:
- Depends heavily on DRM DP public headers (`drm_dp_helper.h`, `drm_dp_mst_helper.h`), EDID helpers, DRM mode/crtc/panel/backlight APIs, Linux I2C, workqueues, polling, and sleep helpers.
- Integrates with driver-provided `drm_dp_aux.transfer()` callbacks and with MST helpers when `aux->is_remote` is set.
- Exports a very wide API surface (`EXPORT_SYMBOL`) used by DP source drivers, bridges, panel drivers, and MST managers.

Risks:
- Behavior is timing/retry sensitive; constants like `AUX_RETRY_INTERVAL`, DPCD polling loops, and assumed I2C speed can mask or expose device quirks.
- Several helpers intentionally encode spec workarounds and vendor quirks (`dpcd_quirk_list`, DPCD probe workaround, LTTPR block-read fallback). Any refactor must preserve hardware-compatibility behavior, not just nominal spec logic.
- Some APIs treat short transfers or unusual return conventions carefully; callers that assume plain byte counts can mis-handle `-EPROTO`, `-EIO`, or “ret==1 means success” semantics.
- There is at least one visible dead-code bug shape: `drm_dp_pcon_frl_configure_2()` returns immediately from `drm_dp_dpcd_write_byte()` and leaves the following `if (ret < 0)` block unreachable.

Study notes:
- The file is best read in subsystems: link training, AUX/DPCD, downstream/branch descriptors, I2C-over-AUX, AUX lifecycle/CRC, DSC/LTTPR, PCON, then eDP backlight.
- Many helpers are pure DPCD bitfield decoders; mapping register constants from `drm_dp_helper.h` while reading is essential.
- Concurrency centers on `aux->hw_mutex`, workqueue-based CRC capture, and reuse of the AUX object as both a transport and an I2C adapter backend.

## `sources/bpf-next/drivers/gpu/drm/display/drm_dp_helper_internal.h`
Purpose: tiny internal header that isolates AUX chardev registration hooks from the main helper implementation.

Important symbols/configuration:
- Declares `drm_dp_aux_dev_init()`, `drm_dp_aux_dev_exit()`, `drm_dp_aux_register_devnode()`, and `drm_dp_aux_unregister_devnode()`.
- Under `CONFIG_DRM_DISPLAY_DP_AUX_CHARDEV`, these are external declarations.
- Otherwise they compile to inline no-op stubs returning success where needed.

Dependencies and integration role:
- Only forward-declares `struct drm_dp_aux`; intended for internal use by `drm_dp_helper.c`.
- Lets `drm_dp_aux_register()` / `drm_dp_aux_unregister()` call devnode hooks unconditionally without scattering `#ifdef` logic in the C file.

Risks:
- Small but important ABI/config boundary: callers rely on no-op behavior when AUX chardev support is disabled.
- Any signature drift here would break the registration path in `drm_dp_helper.c`.

Study notes:
- This file exists to keep build-time feature gating localized.
- It is purely configuration glue; all real behavior lives in the AUX chardev implementation, which is not present in the prompt.
