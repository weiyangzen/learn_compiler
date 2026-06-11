## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.c`
- Purpose: DRM bridge driver for ANX7808/781x SlimPort transmitters. It manages multi-page I2C/regmap access, power/reset GPIOs, DP AUX, EDID, HDMI-in to DP-out setup, and HPD/training interrupts.
- Important symbols/configuration: `struct anx78xx`, `struct anx78xx_platform_data`, per-chip I2C address tables, `anx78xx_poweron()/poweroff()`, `anx78xx_rx_initialization()`, `anx78xx_tx_initialization()`, `anx78xx_dp_link_training()`, bridge hooks, and threaded IRQ handlers.
- Dependencies: Linux I2C/regmap/regulator/GPIO/IRQ APIs; DRM bridge/connector/AUX/EDID helpers; register definitions from the local Analogix headers.
- Integration role: probe allocates a DRM bridge, creates five dummy I2C clients for register pages, validates chip ID, requests HPD and interrupt GPIO IRQs, then exposes a DisplayPort connector through `drm_dp_aux`.
- Risks: `anx78xx_start()` overwrites the return from its initial power-up register write before checking it, so an early failure can be lost; `poweron()/poweroff()` ignore regmap write failures entirely; mode validation hardcodes a simple `154000` kHz ceiling; many hardware sequences rely on magic delays and reserved-bit writes.
- Study notes: EDID is cached until HPD-loss; HPD plug events can power the chip up lazily; HDMI input detection in `anx78xx_handle_hdmi_int_1()` is what actually kicks off DP link training.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-anx78xx.h`
- Purpose: register/bit definitions for ANX78xx RX_P0/RX_P1 and TX_P1 pages.
- Important symbols/configuration: HDMI mute/status bits, TMDS control, audio exception/mode bits, packet/infoframe offsets, HDCP shadow/status fields, DP TX link-training registers, and audio interface registers.
- Dependencies: includes `analogix-i2c-dptx.h` and `analogix-i2c-txcommon.h`, so this header is one layer in the full per-page register map.
- Integration role: gives the C driver symbolic access to otherwise raw page/register constants for receiver setup, AVI/audio packet handling, and training-data tuning.
- Risks: register comments reflect vendor naming and some undocumented fields; correctness depends on page selection being right because many offsets are small and reused across pages.
- Study notes: the file is mostly RX-side definitions plus TX_P1 tuning/audio registers; TX_P0/TX_P2 live in the sibling headers.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.c`
- Purpose: shared helper implementing DP AUX transactions over the ANX I2C DPTX register page using regmap.
- Important symbols/configuration: `AUX_WAIT_TIMEOUT_MS`, `AUX_CH_BUFFER_SIZE`, `anx_dp_aux_wait()`, `anx_dp_aux_address()`, and exported `anx_dp_aux_transfer()`.
- Dependencies: regmap, DRM DP AUX message format, local TX_P0 register definitions from `analogix-i2c-dptx.h`.
- Integration role: used by `analogix-anx78xx.c` as the `drm_dp_aux.transfer` backend for DPCD and EDID traffic.
- Risks: reply handling is simplified to unconditional `DP_AUX_I2C_REPLY_ACK` after success, so native-vs-I2C reply semantics are not preserved; only 16-byte payloads are supported; timeout/error reporting is coarse and polling-based.
- Study notes: address-only AUX transfers are supported through `SP_ADDR_ONLY`; writes preload the hardware buffer, reads fetch it afterward.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-dptx.h`
- Purpose: register map and bitfield definitions for the ANX TX_P0 DisplayPort transmitter page.
- Important symbols/configuration: HDCP control/status, DP system/video/audio control, AUX channel registers, link training registers, downspread/scrambling, packet-send control, and buffer/AUX address fields.
- Dependencies: consumed by both the ANX78xx bridge driver and the shared AUX transfer helper.
- Integration role: this is the core symbolic interface for DP-side programming on the I2C-register-based Analogix parts.
- Risks: many fields are protocol-sensitive; incorrect use can break HDCP, AUX, or training state machines without compile-time clues.
- Study notes: pay attention to the AUX control/address macros and the link-training control block around `0xa0`-`0xe9`, since those drive most runtime behavior.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix-i2c-txcommon.h`
- Purpose: common TX_P2 register/bit definitions for ANX I2C-programmed transmitters.
- Important symbols/configuration: device ID/version registers, power/reset control, video control, analog debug/clock selection, interrupt status/mask registers, and HPD-related bits.
- Dependencies: included by the ANX78xx driver alongside the per-page headers.
- Integration role: centralizes chip-global controls such as power domains, video enable/mute, analog clock setup, and IRQ status decoding.
- Risks: some fields are chip-family quirks or timing-sensitive analog settings; the driver writes several of them during fragile bring-up and hotplug flows.
- Study notes: `SP_POWERDOWN_CTRL_REG`, `SP_VID_CTRL1_REG`, `SP_ANALOG_DEBUG2_REG`, and `SP_COMMON_INT_STATUS4_REG` are the most operationally important definitions.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.c`
- Purpose: generic MMIO-based Analogix DP core driver handling bridge lifecycle, link training, AUX, HPD, PSR, runtime PM, and connector exposure for SoC integrations.
- Important symbols/configuration: `struct analogix_dp_device` flows through `analogix_dp_probe()/bind()/unbind()/resume()/suspend()`, link training state machine helpers, PSR helpers, atomic bridge hooks, and AUX callbacks.
- Dependencies: DRM bridge/connector/panel/EDID/DP helpers, runtime PM, PHY/clock APIs, and low-level register helpers from `analogix_dp_reg.c`.
- Integration role: platform-specific wrappers provide `analogix_dp_plat_data`; this file turns that into a usable eDP/DP bridge with AUX and optional panel support.
- Risks: `analogix_dp_commit()` unconditionally calls `drm_panel_disable()/enable()` even though other paths allow operation without a panel; fast link training verification is compiled out by `static const bool verify_fast_training`; hardware support is limited to legacy DP link rates up to 5.4 Gbps.
- Study notes: the training flow is conventional DP 1.1/1.2 clock-recovery/equalizer logic, while PSR is layered on top of the same AUX path and atomic bridge transitions.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_core.h`
- Purpose: public/private interface header for the Analogix DP core implementation.
- Important symbols/configuration: timeouts and loop limits, DPCD helper macros, enums for training state/patterns/color/analog power, `struct video_info`, `struct link_train`, `struct analogix_dp_device`, and prototypes for all register-layer helpers.
- Dependencies: DRM bridge/crtc/DP helper headers and an external `struct analogix_dp_plat_data` from the public bridge API.
- Integration role: shared contract between the core state machine and the register-access layer; also exposes exported helpers to platform wrappers.
- Risks: state is spread across `video_info`, `link_train`, and platform callbacks, so misuse from wrappers can desynchronize the core; several enums encode hardware values implicitly.
- Study notes: this header is the best overview of the driver’s state model and the split between policy (`core.c`) and register mechanics (`reg.c`).

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.c`
- Purpose: low-level MMIO register programming layer for Analogix DP IP, including reset, interrupt setup, link setup, AUX transfer, video config, and PSR packet send.
- Important symbols/configuration: `analogix_dp_init_analog_param()`, `analogix_dp_set_analog_power_down()`, `analogix_dp_init_aux()`, `analogix_dp_transfer()`, `analogix_dp_send_psr_spd()`, and many per-register read/modify/write helpers.
- Dependencies: raw MMIO (`readl/writel`), polling helpers, PHY API, DRM DP helpers, and constants from `analogix_dp_reg.h`.
- Integration role: all hardware-facing operations in `analogix_dp_core.c` delegate here.
- Risks: `analogix_dp_set_link_bandwidth()` only writes the hardware link-rate register for 1.62 and 2.7 codes even though the core accepts 5.4, so DP 1.2 operation may depend on PHY-side behavior; AUX errors are mostly collapsed to `-EREMOTEIO` after reinitializing AUX; PSR uses vendor-specific magic packet bytes.
- Study notes: Rockchip-specific behavior is embedded in many helpers; AUX transactions are manually serialized in hardware registers rather than through the generic DRM AUX helpers.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/analogix_dp_reg.h`
- Purpose: offset and bitfield definitions for the MMIO Analogix DP block.
- Important symbols/configuration: register offsets for reset/interrupt/video/link/AUX/PSR blocks, training-pattern encodings, power-domain bits, AUX transaction fields, and SOC general control flags.
- Dependencies: consumed by `analogix_dp_reg.c`.
- Integration role: maps the entire MMIO programming surface for the generic DP core.
- Risks: this header mixes standard and Rockchip-specific meanings for some registers/bits; duplicated comment labels and packed bitfield macros make it easy to misuse values if callers do not follow the exact hardware sequence.
- Study notes: the AUX block around `0x780`-`0x7c0` and the link-training block around `0x680` are the key areas to read alongside `analogix_dp_transfer()` and the training code.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/anx7625.c`
- Purpose: full ANX7625 MIPI-to-DP bridge driver with SMBus register paging, DRM bridge/AUX support, DSI or DPI input programming, EDID/HPD handling, runtime PM, HDCP 1.4, audio codec hookup, and Type-C role/status integration.
- Important symbols/configuration: `struct anx7625_data`, `i2c_access_workaround()`, AUX helpers (`anx7625_aux_trans()`), DSI/DPI config paths, EDID readers, HDCP enable/disable, runtime PM callbacks, Type-C message/status helpers, and atomic bridge hooks.
- Dependencies: I2C SMBus, GPIO/regulator/runtime PM/workqueues, DRM bridge/AUX/EDID/HDCP/panel helpers, MIPI DSI, OF graph/AUX bus, HDMI codec, Type-C and USB role-switch APIs.
- Integration role: probe builds seven dummy I2C clients, optional DSI endpoint linkage, optional downstream panel bridge or AUX-bus population, then exposes a DP AUX-backed DRM bridge with hotplug and optional audio/Type-C features.
- Risks: many routines accumulate errors with `ret |= ...`, which obscures the first failing operation and can continue after failure; generic AUX helper returns immediately for zero-length messages instead of issuing an address-only transaction; there are many raw register literals (`0xee`, `0xec`, `0xff`, `0x86`) rather than symbolic names.
- Study notes: HPD can be interrupt-driven or polled; EDID is read through a custom AUX-over-I2C path and cached; `bridge_attach()` requires `DRM_BRIDGE_ATTACH_NO_CONNECTOR`, unlike the older ANX78xx bridge which creates its own connector.

## `sources/bpf-next/drivers/gpu/drm/bridge/analogix/anx7625.h`
- Purpose: ANX7625 register map, firmware-protocol constants, timing/audio constants, and driver-private data structures.
- Important symbols/configuration: page addresses, AUX/flash/PLL/MIPI/video/audio/HDCP register definitions, timing constraints (`PLL_OUT_*`, `SUPPORT_PIXEL_CLOCK`, `HP_MIN`, `HBLANKING_MIN`), and the `anx7625_platform_data` / `anx7625_data` layouts.
- Dependencies: used exclusively by `anx7625.c`, plus kernel DRM/typec/i2c types.
- Integration role: central description of the chip’s seven I2C pages and the driver’s state container.
- Risks: the header exposes a large amount of firmware and register protocol as untyped macros, so accidental page/register confusion is easy; several fields encode hardware workarounds and policy limits that are only explained in comments.
- Study notes: the AUX command/status block on RX_P0 and the MIPI PLL block on RX_P1 are the most important pieces to read with the implementation.

## `sources/bpf-next/drivers/gpu/drm/bridge/aux-bridge.c`
- Purpose: creates a transparent DRM bridge as an auxiliary device, mainly to insert a bridge node into a chain without adding behavior.
- Important symbols/configuration: `drm_aux_bridge_register()`, auxiliary-device lifetime helpers, `struct drm_aux_bridge_data`, and `drm_aux_bridge_attach()`.
- Dependencies: auxiliary bus, OF node propagation, DRM bridge core, `devm_drm_of_get_bridge()`.
- Integration role: probe resolves the downstream bridge from DT and exposes a pass-through bridge that simply re-attaches the encoder to `next_bridge` with `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- Risks: it deliberately implements almost nothing beyond attach, so HPD/EDID/mode handling must come entirely from neighboring bridges.
- Study notes: `bridge.interlace_allowed` and `bridge.ycbcr_420_allowed` are force-enabled to avoid constraining downstream capability.

## `sources/bpf-next/drivers/gpu/drm/bridge/aux-hpd-bridge.c`
- Purpose: auxiliary-device-backed terminal DRM bridge that only provides HPD signaling, intended for DP connectors bridged out of another device.
- Important symbols/configuration: `devm_drm_dp_hpd_bridge_alloc()`, `devm_drm_dp_hpd_bridge_add()`, `drm_dp_hpd_bridge_register()`, `drm_aux_hpd_bridge_notify()`, and `drm_aux_hpd_bridge_probe()`.
- Dependencies: auxiliary bus, OF nodes, DRM bridge core and HPD notification API.
- Integration role: alloc/register helpers let another driver create a DisplayPort bridge endpoint and later push connection changes through `drm_bridge_hpd_notify()`.
- Risks: only HPD is modeled; there is no EDID or attach-to-next-bridge behavior, and attach succeeds only for `DRM_BRIDGE_ATTACH_NO_CONNECTOR`.
- Study notes: the bridge type comes from the auxiliary ID table; in this file the only supported type is `DRM_MODE_CONNECTOR_DisplayPort`.

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/Kconfig`
- Purpose: build-time configuration for Cadence bridge drivers in this subtree.
- Important symbols/configuration: `DRM_CDNS_DSI`, `DRM_CDNS_DSI_J721E`, `DRM_CDNS_MHDP8546`, and `DRM_CDNS_MHDP8546_J721E`.
- Dependencies: all entries depend on `OF`; DSI selects MIPI DSI, panel bridge, PHY, and videomode helpers; MHDP selects DP/HDCP/display helpers and panel bridge.
- Integration role: gates compilation of the Cadence DSI and DP bridge cores and their TI J721E wrapper code.
- Risks: wrappers default to `y` once the parent symbol is enabled, so enabling the core implicitly pulls platform wrapper code unless disabled.
- Study notes: this file is purely declarative but important for understanding which objects in the Makefile can appear together.

## `sources/bpf-next/drivers/gpu/drm/bridge/cadence/Makefile`
- Purpose: object composition for the Cadence bridge drivers.
- Important symbols/configuration: `cdns-dsi.o` from `cdns-dsi-core.o` plus optional `cdns-dsi-j721e.o`; `cdns-mhdp8546.o` from `cdns-mhdp8546-core.o`, `cdns-mhdp8546-hdcp.o`, plus optional `cdns-mhdp8546-j721e.o`.
- Dependencies: directly mirrors the Kconfig symbols defined in the sibling `Kconfig`.
- Integration role: determines final module/built-in object makeup and shows that HDCP support is always part of `cdns-mhdp8546` when that driver is enabled.
- Risks: no logic beyond Kbuild composition; the main thing to watch is that wrapper objects are conditionally appended, not separate modules.
- Study notes: useful as a quick map of source-file grouping before reading the Cadence implementation files.
