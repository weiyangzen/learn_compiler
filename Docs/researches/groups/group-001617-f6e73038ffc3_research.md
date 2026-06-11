## `sources/bpf-next/drivers/gpu/drm/bridge/ite-it66121.c`
- Purpose: DRM bridge driver for ITE IT6610/IT66121/IT66122 HDMI transmitters on I2C. It handles bridge attach, mode programming, EDID/DDC, HPD IRQs, and HDMI audio codec exposure.
- Important symbols/config: large register map/bitfield block for banked 8-bit registers; `struct it66121_ctx` holds regmap, bridge, connector, reset GPIO, bus width, mutex, AVI infoframe state, and audio sub-state; `it66xx_chip_info[]` matches vendor/device IDs to chip variants.
- Core flow: `it66121_probe()` validates DT graph and `bus-width` (12 or 24), enables supplies, resets chip, creates banked regmap, identifies chip, optionally requests IRQ, registers HDMI audio codec, and adds bridge. Mode path is `bridge_attach()` -> `mode_set()` -> `configure_input()`/`configure_afe()` -> unmute in `atomic_enable()`.
- Dependencies/integration: DRM bridge/EDID/infoframe helpers, regmap with range banking, GPIO/reset/regulators, OF graph for upstream/downstream bridge discovery, and `hdmi-codec` platform device for ALSA integration.
- Risks: several explicit `TOFIX` comments show RGB-only assumptions and limited bus-format support; many regmap writes in mode/audio paths ignore partial rollback; EDID/DDC abort/error handling is best-effort; `connector` pointer is transient and relied on by audio ELD reads.
- Study notes: audio handling is substantial here. `it661221_set_ncts()`, `it661221_set_lpcm_audio()`, and `it66121_audio_hw_params()` are the main audio programming path; HPD is driven from threaded IRQ via `drm_bridge_hpd_notify()`.

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8713sx.c`
- Purpose: minimal DRM bridge wrapper plus firmware updater for LT8713SX. The visible bridge side only chains to the next bridge; most code is firmware-flash management over I2C/regmap.
- Important symbols/config: `FW_FILE` is `lt8713sx_fw.bin`; 16-bit logical register space is exposed through paged regmap; `struct lt8713sx` stores firmware buffer, CRCs, bank count, GPIOs, and `ocm_lock` used to stop on-chip MCU during register access.
- Core flow: probe sets up regmap, next bridge, GPIOs, regulators, reset, CRC8 table, and sysfs attribute group. Writing sysfs `lt8713sx_firmware` triggers `lt8713sx_firmware_update()`, which loads firmware, pads to 256 KiB, computes main/bank CRCs, erases flash, writes SRAM-backed pages, validates CRCs, and resets the device.
- Dependencies/integration: firmware loader, CRC8 helpers, regmap page windowing, optional enable GPIO, regulators `vdd` and `vcc`, DRM OF bridge discovery.
- Risks: many helper writes ignore return values entirely; sysfs firmware trigger ignores input payload and performs a full update unconditionally; the driver provides almost no display-mode logic, so it depends heavily on already-configured firmware/next bridge behavior.
- Study notes: this file is more firmware service code than active display bridge logic. `lt8713sx_prepare_firmware_data()` and `lt8713sx_write_data()` define the flash layout assumptions: main firmware in first 64 KiB, then 12 KiB banks.

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt8912b.c`
- Purpose: MIPI DSI to HDMI/LVDS bridge driver for LT8912B. It sets up internal I2C sub-addresses, powers/configures the chip, bridges EDID/HPD detection, and exposes a connector when needed.
- Important symbols/config: dual regmap instances (`I2C_MAIN`, `I2C_CEC_DSI`) reflect chip sub-blocks; `struct lt8912` tracks the DSI host node, dummy I2C clients, regulators, reset GPIO, cached `videomode`, and downstream bridge.
- Core flow: probe parses DT, gets regulators and next bridge, creates dummy I2C devices for the chip’s secondary address space, registers the DRM bridge, then attaches to a remote MIPI DSI host. `mode_set()` caches timings, `enable()` programs video/DDS/LVDS sequences, and connector helpers fetch EDID from the next bridge.
- Dependencies/integration: DRM bridge plus explicit DRM connector, MIPI DSI host registration/attach, regmap, OF graph for DSI host and HDMI connector, bulk regulators.
- Risks: several configuration tables are hardcoded magic values; `lt8912_write_lvds_config()` comments say LVDS config is “not required for HDMI output” but it is always called in `lt8912_video_on()`. `lt8912_probe()` uses `static struct lt8912 *lt;`, which is suspicious for multi-instance safety.
- Study notes: the driver is really a bridge aggregator. It trusts the downstream HDMI connector bridge for EDID/HPD when available and falls back to its own cable-status register only otherwise.

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9211.c`
- Purpose: LT9211 bridge driver for the currently supported path `1xDSI -> 1xLVDS`, despite the chip supporting more conversions.
- Important symbols/config: paged regmap with explicit readable/writable windows; `struct lt9211` stores DSI device, downstream panel bridge, reset GPIO, `vccio` regulator, and LVDS dual-link / pixel-order flags derived from DT.
- Core flow: probe gets reset GPIO, parses DT for `vccio`, dual-link LVDS topology, downstream panel/bridge, and attaches to the MIPI DSI host. Atomic enable powers `vccio`, deasserts reset, inspects output bus format/flags from bridge state, reads chip ID, runs a fixed sequence of RX/timing/PLL/TX programming steps, and enables LVDS output.
- Dependencies/integration: DRM atomic bridge state is important here because LVDS JEIDA/SPWG and DE polarity are taken from `output_bus_cfg`; MIPI DSI host attach; panel bridge creation via `devm_drm_panel_bridge_add()`.
- Risks: the driver assumes RGB888 DSI input only; enable path has many early returns after enabling regulator/reset with no local unwind; chip ID check ignores `REG_CHIPID2_VALUE` even though it is defined.
- Study notes: `lt9211_autodetect_rx()` is notable because it validates detected DSI width/height/format against the adjusted mode before proceeding. This is one of the few bridge drivers here that cross-checks incoming stream characteristics.

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611.c`
- Purpose: LT9611 DSI-to-HDMI bridge driver with EDID, HPD IRQs, HDMI infoframe hooks, and HDMI audio support.
- Important symbols/config: paged regmap; `struct lt9611` tracks up to two DSI inputs, bridge status, AC-mode DT flag, power/sleep state, cached EDID buffer, and HDMI audio metadata exposed via `drm_bridge`.
- Core flow: probe parses DT for one or two DSI sources and downstream bridge, initializes GPIOs/regulators, powers/resets chip, reads revision, requests IRQ, advertises HDMI-related bridge ops, adds bridge, then attaches one or two DSI devices. Atomic enable programs MIPI input, PLL, video timing, PCR, powers on the block, programs HDMI digital/PHY state, updates infoframes, and enables output.
- Dependencies/integration: DRM HDMI bridge helper callbacks are implemented directly (`hdmi_write_*_infoframe`, audio startup/prepare/shutdown, TMDS-rate validation); bridge uses next downstream object for detect/EDID/HPD semantics. Audio is integrated through `drm_bridge` HDMI-audio fields rather than a separate codec device.
- Risks: EDID logic only supports the base block plus one extension; several register-write-heavy helper paths ignore return values; `bridge_edid_read()` powers the device on but never powers it back off; IRQ handler emits KMS hotplug directly.
- Study notes: this file is a good example of newer DRM bridge HDMI integration. The HDMI infoframe methods map straight to device registers and let generic HDMI state helpers generate payloads.

## `sources/bpf-next/drivers/gpu/drm/bridge/lontium-lt9611uxc.c`
- Purpose: LT9611UXC DSI-to-HDMI bridge driver with firmware-version gating, optional firmware update through sysfs, HPD/EDID interrupt handling, and basic HDMI audio support.
- Important symbols/config: `FW_FILE` is `lt9611uxc_fw.bin`; `ocm_lock` gates register access by stopping the on-chip MCU; `wq` and `work` coordinate EDID-ready and HPD-notify events; `lt9611uxc_modes[]` is a whitelist of supported output modes.
- Core flow: probe sets up regmap, DT, GPIOs, regulators, reset, reads chip revision and firmware version, optionally forces firmware update if version is zero, requests IRQ, advertises bridge ops, attaches one or two DSI devices, and adds sysfs `lt9611uxc_firmware`. Mode programming only writes timing registers in `mode_set()`.
- Dependencies/integration: regmap, firmware loader, threaded IRQ, workqueue, waitqueue for EDID readiness, MIPI DSI host attach, DRM HDMI audio helper notification on HPD.
- Risks: `lt9611uxc_firmware_update()` appears to invert verification logic: `!memcmp(...)` means buffers match, but the code reports update failure in that case. `lt9611uxc_get_edid_block()` always returns `0` even if `regmap_noinc_read()` fails. EDID wait state is edge-driven and not obviously reset before each read.
- Study notes: HPD support depends on firmware version (`>= 0x40`). This driver is more firmware-dependent than `lt9611.c`; many behaviors are delegated to resident firmware rather than programmed inline.

## `sources/bpf-next/drivers/gpu/drm/bridge/lvds-codec.c`
- Purpose: generic LVDS encoder/decoder wrapper that exposes a DRM bridge around simple power GPIO/regulator control plus an attached panel bridge.
- Important symbols/config: `struct lvds_codec` stores panel bridge, optional `powerdown` GPIO, `vcc` regulator, connector type derived from OF match data, and a single LVDS input bus format.
- Core flow: probe looks up the remote panel, wraps it with `devm_drm_panel_bridge_add_typed()`, optionally parses LVDS `data-mapping` and `pclk-sample`, sets bridge timings, and adds the bridge. Enable/disable only toggles regulator and powerdown GPIO.
- Dependencies/integration: OF graph, panel bridge helper, `drm_of_lvds_get_data_mapping()`, bridge atomic bus-format negotiation through `atomic_get_input_bus_fmts()`.
- Risks: behavior is intentionally thin; if DT lacks `data-mapping`, the driver only warns and leaves legacy behavior. There is no active mode validation or EDID support.
- Study notes: this is infrastructure glue rather than chip programming. It is useful as a contrast with more stateful bridge drivers in this set.

## `sources/bpf-next/drivers/gpu/drm/bridge/megachips-stdpxxxx-ge-b850v3-fw.c`
- Purpose: composite driver for GE B850v3 firmware, spanning two physical MegaChips devices: STDP4028 for HPD/link status and STDP2690 for EDID.
- Important symbols/config: a single global `ge_b850v3_lvds_ptr` and global mutex combine two independent I2C client probes into one logical DRM bridge/connector. STDP4028 register constants drive IRQ and link-state handling.
- Core flow: each I2C probe stores its client in the shared object; registration only happens once both devices are present. The resulting DRM bridge supports detect and EDID, and optionally creates its own DisplayPort connector if attach flags require it.
- Dependencies/integration: raw SMBus/I2C transactions rather than regmap; DRM bridge plus explicit connector; threaded IRQ from STDP4028 triggers `drm_kms_helper_hotplug_event()`.
- Risks: global singleton design means only one such bridge assembly can exist; error handling is thin; `stdp2690_read_block()` returns `-1` on transfer failure instead of a kernel errno. Lifetime coordination between the two I2C drivers is fragile.
- Study notes: this file is mostly coordination glue for split hardware ownership. The actual video pipeline is firmware-managed and opaque to the driver.

## `sources/bpf-next/drivers/gpu/drm/bridge/microchip-lvds.c`
- Purpose: platform DRM bridge for Microchip SAM9X75 LVDS controller. It enables an on-chip LVDS serializer and chains to a panel bridge.
- Important symbols/config: direct MMIO register definitions for LVDSC control/config/status/write-protect; `struct mchp_lvds` holds MMIO base, `pclk`, and downstream panel bridge.
- Core flow: probe maps registers, gets `pclk`, discovers downstream panel/bridge from OF graph, enables runtime PM, and adds the bridge. `enable()` prepares the clock, resumes runtime PM, and runs `lvds_serialiser_on()` to clear write-protect, wait for config sync, program JEIDA/unbalanced/24-bit flags, and set serializer enable.
- Dependencies/integration: platform MMIO, runtime PM, clock framework, panel bridge discovery via `devm_drm_of_get_bridge()`.
- Risks: disable path does not explicitly turn serializer off; configuration is fixed to JEIDA 24-bit with no DT-driven variation; timeout in `lvds_serialiser_on()` only logs and returns void, so the caller cannot react.
- Study notes: unlike the many I2C bridge chips here, this is an SoC-integrated output block with very little dynamic negotiation.

## `sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.c`
- Purpose: Northwest Logic MIPI DSI host/bridge driver for i.MX8, integrating a DRM bridge on the output side and a `mipi_dsi_host` for command/video transport.
- Important symbols/config: `struct nwl_dsi` holds bridge, DSI host, PHY, clocks, mux, four reset controls, transfer state, and SoC quirk flags. Transfer handling uses `struct nwl_dsi_transfer` with completion-based IRQ completion.
- Core flow: probe parses clocks/PHY/resets/mux/MMIO/IRQ, registers the DSI host, selects LCDIF or DCSS input via graph/mux, and adds the DRM bridge. `mode_set()` computes D-PHY timings, resumes power, enables clocks, deasserts resets in the required order, configures host and DPI blocks, and powers the PHY. Atomic enable finally deasserts DPI reset. DSI command transfers run through `nwl_dsi_host_transfer()` plus IRQ-driven completion.
- Dependencies/integration: MMIO regmap, MIPI DSI host APIs, PHY MIPI-DPHY configuration helpers, runtime PM, input mux control, DRM atomic bridge state, and SoC revision matching for errata quirk `E11418_HS_MODE_QUIRK`.
- Risks: reset sequencing is delicate and explicitly documented as partly out-of-order versus ideal panel configuration flow; error handling uses a latched `dsi->error` side channel, which is compact but easy to misuse; transfer direction detection relies on message type checks.
- Study notes: this is the most host-controller-like file in the set. The helper trio `ps2bc()`, `ui2bc()`, `us2lp()` and the reset-order comments are key to understanding timing and bring-up.

## `sources/bpf-next/drivers/gpu/drm/bridge/nwl-dsi.h`
- Purpose: register and bitfield definition header for `nwl-dsi.c`.
- Important symbols/config: register offsets for host, DPI, packet, and IRQ blocks; IRQ status/mask bits; packed-field helpers for TX packet control and RX packet parsing; symbolic encodings for video mode and pixel formats.
- Dependencies/integration: heavily coupled to `nwl-dsi.c`; uses `FIELD_PREP`/`FIELD_GET` and kernel bit macros.
- Risks: no abstractions beyond macros, so misuse in the C file will compile cleanly. The naming distinguishes DPI “color coding” from payload “pixel format”; that split is easy to confuse when extending the driver.
- Study notes: keep this header open while reading transfer code. `NWL_DSI_WC`, `NWL_DSI_TX_DT`, `NWL_DSI_RX_DT`, and IRQ bits are the most important macros.

## `sources/bpf-next/drivers/gpu/drm/bridge/nxp-ptn3460.c`
- Purpose: NXP PTN3460 eDP-to-LVDS bridge driver with EDID emulation support and optional connector creation.
- Important symbols/config: `struct ptn3460_bridge` stores I2C client, downstream panel bridge, powerdown/reset GPIOs, `edid_emulation` selector, and a local connector. Registers `0x84/0x85` control EDID emulation/SRAM loading.
- Core flow: probe gets the downstream bridge, power/reset GPIOs, reads `edid-emulation` from DT, sets bridge ops/type, and adds the bridge. `pre_enable()` powers and resets the bridge, waits for the datasheet startup window, and selects the EDID image. EDID reads use raw I2C reads from address `0x0`.
- Dependencies/integration: raw I2C send/recv, DRM bridge plus optional DRM connector, OF property `edid-emulation`.
- Risks: EDID support is only for a single 128-byte block via `drm_edid_alloc()`, so no extension handling is visible here. Connector uses HPD polling, but no actual hardware HPD handling is implemented. The power-on path reads EDID by temporarily enabling the bridge if it was off.
- Study notes: the driver’s unique feature is selecting among firmware-provided EDID images rather than reading sink EDID over DDC.

## `sources/bpf-next/drivers/gpu/drm/bridge/panel.c`
- Purpose: core helper that wraps a `drm_panel` as a `drm_bridge`, and optionally creates a connector for it. This is shared infrastructure rather than hardware-specific driver logic.
- Important symbols/config: `struct panel_bridge` contains bridge, connector, panel, and connector type. Public helpers include `drm_panel_bridge_add*()`, `devm_drm_panel_bridge_add*()`, `drmm_panel_bridge_add()`, `drm_panel_bridge_remove()`, and `drm_panel_bridge_connector()`.
- Core flow: attach optionally creates a connector; atomic pre-enable/enable/disable/post-disable forward to `drm_panel_prepare/enable/disable/unprepare`, with self-refresh checks to avoid redundant panel sequencing. Debugfs is forwarded if the panel implements it.
- Dependencies/integration: DRM atomic helpers, panel API, managed-resource helpers (`devres`, `drmm_add_action_or_reset`), OF helpers for converting a panel endpoint to a bridge.
- Risks: connector cleanup relies on manual checks because allocation lifetime is not fully DRM-managed in all paths; deprecated typed variants still exist for panels lacking connector types.
- Study notes: this file explains why many drivers in this group call `devm_drm_panel_bridge_add()` or `devm_drm_of_get_bridge()`. It is central bridge/panel glue.

## `sources/bpf-next/drivers/gpu/drm/bridge/parade-ps8622.c`
- Purpose: Parade PS8622/PS8625 eDP-to-LVDS bridge driver with optional internal PWM backlight control.
- Important symbols/config: `struct ps8622_bridge` stores downstream panel bridge, optional 1.2V regulator, sleep/reset GPIOs, backlight device, and configured/current lane counts. `ps8622_send_config()` is a long sequence of page-relative I2C writes that programs the chip.
- Core flow: probe discovers downstream bridge, optional regulator, sleep/reset GPIOs, lane count from device ID plus DT override, optional internal backlight, then adds the LVDS bridge. `pre_enable()` sequences power, sleep, reset timing using datasheet windows, sends the full register configuration, and marks the bridge enabled. `post_disable()` powers down with required delays.
- Dependencies/integration: raw I2C page addressing (`client->addr + page`), DRM bridge chaining, optional Linux backlight framework, OF `lane-count` and `use-external-pwm`.
- Risks: configuration is mostly hardcoded magic values; any I2C failure collapses to `-EIO` without granular recovery; attach uses `ps8622->bridge.encoder` instead of the passed `encoder`, which works only if bridge state is already set as expected.
- Study notes: the power-sequencing comments are detailed and worth reading. This file mixes transport-bridge setup and panel-backlight control in one driver.
