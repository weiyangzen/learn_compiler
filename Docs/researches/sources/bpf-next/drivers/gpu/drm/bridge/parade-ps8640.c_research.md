# Research: sources/bpf-next/drivers/gpu/drm/bridge/parade-ps8640.c

Source group: `group-001618-4fdd5158356c`
Grouped report: `Docs/researches/groups/group-001618-4fdd5158356c_research.md`

## `sources/bpf-next/drivers/gpu/drm/bridge/parade-ps8640.c`
- Purpose: DRM bridge driver for the Parade PS8640 DSI-to-eDP converter. It models the chip as a MIPI DSI endpoint upstream and a DRM DP AUX/eDP bridge downstream, with runtime-PM-managed power sequencing.
- Important symbols/config: `struct ps8640` holds the bridge, AUX channel, DSI device, 8 I2C “page” clients, per-page `regmap`s, regulators, reset/powerdown GPIOs, and `aux_lock`. `enum page_addr_offset` and `ps8640_regmap_config[]` encode the chip’s multi-address register layout.
- Core control flow: `_ps8640_wait_hpd_asserted()` polls `PAGE2_GPIO_H`/`PS_GPIO9` as a firmware-defined HPD proxy, with a one-time extra 50 ms delay after reset. `ps8640_aux_transfer_msg()` converts `drm_dp_aux_msg` traffic into the chip’s SWAUX register protocol and maps hardware status into DP AUX/I2C reply codes. `ps8640_resume()` performs the regulator/GPIO double-reset sequence and sets `need_post_hpd_delay`.
- Dependencies: Linux I2C/regmap/regulator/GPIO/runtime-PM APIs; DRM bridge, DP AUX, EDID, DSI, and OF graph helpers. It also depends on `devm_of_dp_aux_populate_bus()` to discover a downstream AUX-bus panel when present.
- Integration role: `ps8640_bridge_get_dsi_resources()` binds to the upstream DSI host from `port@0`; `ps8640_bridge_link_panel()` binds the downstream panel bridge from `port@1` or AUX bus; `ps8640_bridge_attach()` registers the DP AUX adapter and attaches the panel bridge into the DRM pipeline.
- Risks: AUX transaction error handling is uneven in the visible code. `regmap_bulk_write()` and some `regmap_write()/poll` calls in `ps8640_aux_transfer_msg()` ignore return values, and the `PAGE0_SWAUX_STATUS` read checks stale `ret`, which can mask I/O failures. Several timings are explicitly “mystery” delays, so bring-up is hardware-sensitive.
- Study notes: Focus on the page-0 SWAUX transaction format, page-2 HPD/MCS/I2C-bypass controls, and page-3 VDO enable/disable path. The probe path is a good example of a bridge that exposes both a DSI device and a DP AUX adapter.
