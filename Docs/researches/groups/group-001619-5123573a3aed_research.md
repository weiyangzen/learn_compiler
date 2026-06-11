## `sources/bpf-next/drivers/gpu/drm/bridge/simple-bridge.c`
Purpose: minimal DRM bridge driver for “dumb” external bridges/DACs that mostly need power sequencing plus connector exposure. It wraps a downstream `next_bridge`, optionally exposes a connector, and optionally supplies timing metadata for specific chips.

Important symbols/configuration:
- `struct simple_bridge_info`: per-compatible static data, especially `timings` and DRM `connector_type`.
- `struct simple_bridge`: owns `drm_bridge`, `drm_connector`, optional `vdd` regulator, optional `enable` GPIO.
- `simple_bridge_get_modes()`: prefers downstream bridge EDID via `DRM_BRIDGE_OP_EDID`; otherwise falls back to no-EDID modes up to 1920x1200 with preferred 1024x768.
- `simple_bridge_attach()`: always attaches the downstream bridge, then creates a connector unless `DRM_BRIDGE_ATTACH_NO_CONNECTOR` was requested.
- `simple_bridge_probe()`: finds downstream bridge from OF graph port 1, acquires optional power resources, publishes bridge timings from OF match data.

Dependencies/integration:
- Linux platform driver + OF graph discovery.
- DRM bridge/connector/EDID helpers.
- Integrates as a pass-through bridge in a larger display pipeline; downstream bridge presence is mandatory.

Risks:
- `simple_bridge_connector_detect()` and EDID paths assume `next_bridge` exists and supports requested ops as expected.
- Power sequencing is very simple: regulator enable then GPIO high, reverse on disable; no chip-specific delays.
- Several compatibles only provide connector type, so electrical timing correctness depends on downstream/display side.

Study notes:
- This file is mostly infrastructure glue plus OF match table.
- The OF match data documents supported bridge/DAC identities and whether custom `drm_bridge_timings` are needed.

## `sources/bpf-next/drivers/gpu/drm/bridge/ssd2825.c`
Purpose: SPI-controlled Solomon SSD2825 RGB-to-MIPI DSI bridge driver. It exposes a `mipi_dsi_host`, configures bridge registers over SPI, then drives a downstream DSI panel or bridge.

Important symbols/configuration:
- Register macro block defines SSD2825 programming model.
- `struct ssd2825_priv`: SPI device, reset GPIO, regulators, optional TX clock, DSI host, DRM bridge, output target, timing/PLL parameters.
- Low-level accessors: `ssd2825_write_raw()`, `ssd2825_write_reg()`, `ssd2825_read_reg()`, `ssd2825_write_dsi()`.
- DSI host ops:
  - `ssd2825_dsi_host_attach()`: validates video mode, finds downstream panel/bridge from OF, derives `pd_lines`.
  - `ssd2825_dsi_host_transfer()`: supports only write transactions; RX is explicitly unsupported.
- PLL/timing path:
  - `construct_pll_config()` computes multiplier/divider and caches actual PLL/nibble rates.
  - `ssd2825_setup_pll()` derives LP clock divider and HS delay fields.
- Bridge atomic ops sequence:
  - `atomic_pre_enable`: power up, reset, program pixel format/timings/PLL/config, enable panel.
  - `atomic_enable`: switch to final video-enabled config.
  - `atomic_disable`: disable video, assert reset, drop regulators/clock.

Dependencies/integration:
- Linux SPI, regulator bulk API, optional clock, GPIO reset.
- DRM bridge + MIPI DSI host/panel bridge APIs.
- OF graph is used twice: input endpoint for `bus-width`, output endpoint for attached panel/bridge.

Risks:
- Many `ssd2825_write_reg()` calls in enable/setup paths ignore return values; partial hardware programming failures may go unnoticed.
- `ssd2825_dsi_host_transfer()` returns `0` for read message types instead of an error, which may confuse callers expecting normal DSI read semantics.
- Timing math assumes valid `pd_lines`, lane count, and datasheet-derived delays; malformed DT properties can produce fragile PLL/delay programming.

Study notes:
- This driver bridges two subsystems: SPI register programming and DSI host emulation.
- Default bus timings are published through `default_ssd2825_timings`, so upstream bridge logic can honor sampling/polarity expectations.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Kconfig`
Purpose: Kconfig definitions for Synopsys DesignWare DRM bridge components: DP, HDMI, HDMI audio/CEC subdrivers, QP HDMI, and MIPI DSI variants.

Important symbols/configuration:
- Core libraries: `DRM_DW_DP`, `DRM_DW_HDMI`, `DRM_DW_HDMI_QP`, `DRM_DW_MIPI_DSI`, `DRM_DW_MIPI_DSI2`.
- Audio subdrivers:
  - `DRM_DW_HDMI_AHB_AUDIO`
  - `DRM_DW_HDMI_I2S_AUDIO`
  - `DRM_DW_HDMI_GP_AUDIO`
- CEC subdrivers:
  - `DRM_DW_HDMI_CEC`
  - `DRM_DW_HDMI_QP_CEC`
- `select` lines show hard dependencies on DRM helpers, `REGMAP_MMIO`, MIPI DSI core, panel bridge, and ALSA/CEC subsystems.

Dependencies/integration:
- This file controls which source objects in `Makefile` are built.
- Audio subdrivers are intentionally separate so SoC/platform code can opt into only the transport it uses.

Risks:
- Several core symbols have no prompt, implying they are selected by higher-level SoC drivers rather than user-facing menu choices.
- `select` can force-enable helper subsystems; dependency auditing matters when porting configs.

Study notes:
- Good map of feature partitioning in this directory.
- QP and classic HDMI are split as separate IP families.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/Makefile`
Purpose: build map from Kconfig symbols to Synopsys bridge object files.

Important symbols/configuration:
- Core objects: `dw-dp.o`, `dw-hdmi.o`, `dw-hdmi-qp.o`, `dw-mipi-dsi.o`, `dw-mipi-dsi2.o`.
- Optional subdrivers: `dw-hdmi-ahb-audio.o`, `dw-hdmi-gp-audio.o`, `dw-hdmi-i2s-audio.o`, `dw-hdmi-cec.o`.

Dependencies/integration:
- Mirrors the Kconfig partitioning exactly.
- Confirms `dw-dp.c` and `dw-hdmi-qp.c` are library-style bridge implementations, not standalone platform drivers in this subset.

Risks:
- None in logic; this file is purely build wiring.

Study notes:
- Useful for locating which features are independently modularized versus compiled into the core bridge library.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-dp.c`
Purpose: Synopsys DesignWare DisplayPort transmitter core library. It binds MMIO, PHY, AUX, HPD, SDP, link training, and DRM bridge behavior for platform drivers that embed this IP.

Important symbols/configuration:
- Large register macro set defines controller, PHY, AUX, HPD, audio/SDP, and HDCP register fields.
- Core state:
  - `struct dw_dp`: bridge instance, regmap, PHY, clocks/reset, AUX channel, HPD work, link state, platform data, SDP allocation bitmap.
  - `struct dw_dp_link`: cached DPCD caps, negotiated rate/lanes, sink count, VSC SDP support, training state.
  - `struct dw_dp_bridge_state`: bridge atomic state carrying selected mode/bus format/color properties.
- Format handling:
  - `dw_dp_output_formats[]` maps media bus formats to DP video mapping, color format, bpc, and bpp.
  - `dw_dp_bridge_atomic_get_output_bus_fmts()` filters formats against sink capabilities, max_bpc, 4:2:0 rules, and bandwidth.
- Link management:
  - `dw_dp_link_parse()` reads DPCD/descriptor/sink count and derives caps.
  - `dw_dp_link_train_*()` implements full and fast link training with voltage swing/pre-emphasis updates via PHY + DPCD.
  - `dw_dp_link_downgrade()` lowers link rate if training fails and remaining bandwidth still fits the selected mode.
- Video programming:
  - `dw_dp_video_enable()` programs MSA, polarity, timing registers, TU parameters, hblank interval, and optional VSC SDP.
- AUX/HPD:
  - `dw_dp_aux_transfer()` issues up to 16-byte AUX/I2C transactions and waits on IRQ completion.
  - IRQ path handles HPD and AUX reply events; HPD defers to `dw_dp_hpd_work()`.
- Public entrypoint:
  - `dw_dp_bind()` allocates the bridge, sets up regmap/PHY/clocks/reset/AUX/IRQ, attaches bridge to encoder, and exports the symbol.

Dependencies/integration:
- Heavy use of DRM DP helpers, `drm_bridge_connector`, AUX helper APIs, PHY framework, regmap MMIO, platform resources.
- Designed as a reusable library called by SoC-specific drivers via `dw_dp_bind()` and platform data (`max_link_rate`, pixel mode).
- Bridge advertises `DETECT`, `EDID`, and `HPD` ops and creates the connector elsewhere through generic bridge code.

Risks:
- `dw_dp_video_need_vsc_sdp()` returns `-EINVAL` in a `bool` function when bridge state is missing; that coerces to `true` and is an implementation smell.
- `dw_dp_bind()` first allocates with `devm_kzalloc()` then overwrites `dp` with `devm_drm_bridge_alloc()`, leaving an unnecessary managed allocation.
- Some IRQ/reset/link transitions are timing-sensitive; failures in PHY/AUX training can cascade into mode validation or HPD behavior.
- SDP bank handling reserves bit 0 during enable without local explanation; study together with hardware SDP bank numbering.

Study notes:
- This is the central file for DP behavior: read it in layers: bind/init, AUX/HPD, link parsing/training, video setup, then bridge atomic hooks.
- The code assumes platform PHY driver exposes DP-specific `phy_configure()` semantics for rate/lanes/voltage settings.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-ahb-audio.c`
Purpose: ALSA PCM driver for the DesignWare HDMI AHB DMA audio interface, aimed at classic DW HDMI blocks such as i.MX6.

Important symbols/configuration:
- Register/bit enum covers DMA config/start/stop, interrupt mute/status, thresholds, and address registers.
- `struct snd_dw_hdmi`: ALSA card/PCM state, hardware callback data, DMA buffer bookkeeping, reformatter function, precomputed IEC channel-status bits.
- Reformatters:
  - `dw_hdmi_reformat_iec958()` repacks IEC958 subframes into hardware layout.
  - `dw_hdmi_reformat_s24()` synthesizes IEC status/parity for raw 24-bit PCM.
  - `dw_hdmi_create_cs()` builds 192-frame IEC channel-status table.
- DMA control:
  - `dw_hdmi_start_dma()` reformats a period into preallocated DMA buffer, arms start/stop addresses, unmasks DONE interrupt, starts DMA.
  - `snd_dw_hdmi_irq()` handles period completion and chains the next DMA period.
- ALSA ops: open/close/hw_params/hw_free/prepare/trigger/pointer/page.
- Probe logic validates HDMI revision (`0x0a` or `0x1a`), creates ALSA card/PCM, and preallocates DMA pages.

Dependencies/integration:
- Depends on `struct dw_hdmi_audio_data` from `dw-hdmi-audio.h`; parent DW HDMI core provides MMIO base, IRQ, HDMI handle, and ELD callback.
- Integrates with ALSA PCM directly, not `hdmi-codec`.
- Uses DW HDMI exported helpers like `dw_hdmi_set_sample_rate()`, `dw_hdmi_audio_enable()`, channel allocation/count setters.

Risks:
- Pointer reporting is approximate by design; exact hardware address reads are avoided because 32-bit DMA position is not safely readable via 8-bit accesses.
- CPU-side reformatting is mandatory per period; throughput and latency depend on period sizing.
- Suspend/resume support is compiled out unless `IS_NOT_BROKEN`, reflecting incomplete tested PM behavior.

Study notes:
- The split between user-visible runtime buffer and hardware DMA buffer is deliberate: hardware expects packed HDMI frames, not raw ALSA format.
- Revision-specific threshold tuning is board/IP-version sensitive.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-audio.h`
Purpose: shared small interface header for DW HDMI audio helper drivers.

Important symbols/configuration:
- `struct dw_hdmi_audio_data`: shared AHB/GP audio handoff from DW HDMI core, carrying MMIO base, physical address, IRQ, HDMI pointer, ELD callback.
- `struct dw_hdmi_i2s_audio_data`: I2S-specific handoff with abstracted register read/write callbacks and ELD callback.

Dependencies/integration:
- Consumed by `dw-hdmi-ahb-audio.c`, `dw-hdmi-gp-audio.c`, and `dw-hdmi-i2s-audio.c`.
- Lets transport-specific audio drivers stay separate from the main DW HDMI core implementation.

Risks:
- Pure ABI-style header; field layout changes would affect multiple modules.

Study notes:
- The AHB/GP paths receive direct MMIO base/IRQ, while I2S receives generic read/write function pointers instead.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.c`
Purpose: platform CEC driver for classic DW HDMI hardware. It wraps the DW HDMI CEC register block with Linux CEC adapter APIs and notifier registration.

Important symbols/configuration:
- Register enum defines CEC control/status, TX/RX FIFOs, interrupt/mute, logical address registers.
- `struct dw_hdmi_cec`: HDMI backpointer, ops table, logical address bitmap, CEC adapter, RX/TX completion flags, notifier, saved PM register state.
- `dw_hdmi_cec_log_addr()`: programs logical addresses and broadcast enable bit.
- `dw_hdmi_cec_transmit()`: writes message bytes, sets transmit count, starts transfer with timing mode based on `signal_free_time`.
- IRQ split:
  - hardirq acknowledges status, translates TX results, copies RX bytes on `EOM`.
  - threaded irq calls `cec_transmit_attempt_done()` / `cec_received_msg()`.
- `dw_hdmi_cec_enable()`: masks/unmasks CEC interrupts and delegates block enable/disable to hardware ops.
- Probe allocates adapter, requests threaded IRQ, registers CEC notifier and adapter.

Dependencies/integration:
- Depends on `struct dw_hdmi_cec_data` and `dw_hdmi_cec_ops` callbacks supplied by the HDMI core/platform wrapper.
- Uses Linux CEC framework plus `cec-notifier` to associate with the HDMI connector/device.

Risks:
- TX `attempts` parameter is ignored; hardware always uses selected control mode without software retry handling.
- RX/TX completion uses shared flags between hardirq and thread, relying on simple ordering barriers.
- PM resume only restores address/mask/polarity registers, not a full hardware reinit.

Study notes:
- This is a thin adaptation layer around a register block; the actual DW HDMI core owns register access and hardware power gating.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-cec.h`
Purpose: shared header for the classic DW HDMI CEC helper driver.

Important symbols/configuration:
- `struct dw_hdmi_cec_ops`: register access and enable/disable hooks implemented by the parent HDMI core.
- `struct dw_hdmi_cec_data`: platform data bundle carrying HDMI handle, ops, and IRQ.

Dependencies/integration:
- Consumed by `dw-hdmi-cec.c`.
- Provides the minimal ABI surface between the standalone platform CEC driver and DW HDMI core.

Risks:
- Header-level coupling is tight: callback semantics must match the CEC driver’s assumptions about register width and power state.

Study notes:
- The separation mirrors the audio helpers: small shared contract, standalone subdriver implementation.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-gp-audio.c`
Purpose: General Purpose Audio wrapper for DW HDMI using the generic `hdmi-codec` framework rather than a custom ALSA PCM engine.

Important symbols/configuration:
- `struct snd_dw_hdmi`: only stores shared audio handoff data, child codec platform device, and a position field.
- `audio_hw_params()`: sets sample rate, channel count/allocation, non-PCM flag, sample width, and whether samples are IEC958-packed.
- `audio_mute_stream()`: toggles `dw_hdmi_audio_enable()/disable()`.
- `audio_get_eld()` and `audio_hook_plugged_cb()` expose ELD and hotplug callback plumbing to `hdmi-codec`.
- Probe registers an `hdmi-codec` child platform device with `.i2s = 1`, `.spdif = 0`, max 8 channels.

Dependencies/integration:
- Depends on DW HDMI core helper functions and `struct dw_hdmi_audio_data`.
- Delegates PCM/DMA handling to the `hdmi-codec` stack and the actual SoC audio backend.

Risks:
- `audio_shutdown()` is empty, so all shutdown behavior relies on external mute callbacks / codec lifecycle.
- The `.i2s = 1` flag is slightly counterintuitive for a “GP audio” wrapper; actual transport assumptions must be checked in parent integration.

Study notes:
- Compared with AHB audio, this file is deliberately thin and codec-centric.
- Useful when the SoC already has a standard ALSA/ASoC path and only needs HDMI codec glue.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-i2s-audio.c`
Purpose: `hdmi-codec` integration for the DW HDMI I2S audio input block.

Important symbols/configuration:
- Inline `hdmi_write()` / `hdmi_read()` forward to callback-based accessors from `dw_hdmi_i2s_audio_data`.
- `dw_hdmi_i2s_hw_params()`:
  - rejects clock-provider mode,
  - resets audio FIFOs,
  - selects active I2S lanes based on channel count,
  - configures sample width and I2S/Right-J/Left-J/DSP format,
  - programs sample rate, channel status/count/allocation in DW HDMI core.
- `dw_hdmi_i2s_audio_startup()` / `shutdown()` directly toggle HDMI audio path.
- `dw_hdmi_i2s_get_dai_id()` expects HDMI audio endpoint on OF graph port 2.
- Probe registers an `hdmi-codec` platform device via `platform_device_register_full()`.

Dependencies/integration:
- Uses `dw-hdmi.h` register definitions plus DW HDMI exported helpers.
- Fits into ASoC via `hdmi-codec`, with DAI identification driven by OF graph endpoint parsing.

Risks:
- Format support is limited to explicit `hdmi-codec` enums; unsupported combinations fail early.
- `fmt->bit_clk_provider | fmt->frame_clk_provider` uses bitwise OR in a boolean test; correct enough here, but noteworthy style.
- OF expectation “port 2” is hard-coded and platform-sensitive.

Study notes:
- This is the cleanest audio wrapper in the subset: most work is parameter translation into DW HDMI registers.
- It differs from GP audio mainly in explicit low-level I2S lane/register programming.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.c`
Purpose: Synopsys DW HDMI QP transmitter library. It provides DRM bridge operations, infoframe/audio programming, internal DDC/I2C access, optional CEC adapter glue, and platform bind/resume helpers for the newer QP HDMI IP.

Important symbols/configuration:
- `common_tmds_n_table[]` / `common_tmds_cts_table[]`: precomputed audio clocking values for common TMDS rates.
- Core state:
  - `struct dw_hdmi_qp`: DRM bridge, regmap, internal I2C adapter state, optional CEC state, PHY ops/data, TMDS rate cache, HPD behavior.
  - `struct dw_hdmi_qp_i2c`: serialized internal I2C engine with completion + interrupt status.
- Audio path:
  - `dw_hdmi_qp_set_audio_interface()`, `dw_hdmi_qp_set_channel_status()`, `dw_hdmi_qp_set_sample_rate()`.
  - Bridge HDMI-audio callbacks implement startup/shutdown/prepare for `hdmi-codec`-style use.
  - Dynamic `N` computation via `dw_hdmi_qp_compute_n()` when TMDS rate is not in the lookup table.
- Bridge display path:
  - `atomic_enable/disable` initialize PHY, set DVI/HDMI op mode, cache `tmds_char_rate`, and update connector infoframes.
  - `detect()` either uses PHY HPD or, with `no-hpd`, falls back to EDID/DDC probing.
  - Multiple `hdmi_write_*_infoframe()` / `clear_*_infoframe()` methods program packet scheduler registers.
- Internal I2C/DDC:
  - `dw_hdmi_qp_i2c_xfer()` handles EDID/SCDC-style traffic using the block’s I2C engine and IRQ-completion model.
  - DDC/CI address `0x37` is explicitly unsupported.
- Optional CEC:
  - Under `CONFIG_DRM_DW_HDMI_QP_CEC`, the file implements bridge CEC callbacks and IRQ handlers.
- Public entrypoints:
  - `dw_hdmi_qp_bind()`, `dw_hdmi_qp_suspend()`, `dw_hdmi_qp_resume()`.

Dependencies/integration:
- Depends on platform-supplied PHY ops via `dw_hdmi_qp_plat_data` from external headers.
- Uses regmap MMIO, DRM HDMI state/infoframe helpers, `hdmi-codec`, internal DDC bus, and optional connector-backed CEC helper APIs.
- Exposes a bridge with `DRM_BRIDGE_OP_HDMI`, audio, HDR DRM infoframe, SPD infoframe, detect/EDID, and optionally HPD/CEC.

Risks:
- `no-hpd` mode is explicitly incomplete for scrambling/high-rate HDMI; comment notes missing restrictions for modes above HDMI 1.4 TMDS limits.
- I2C engine only supports a subset of transactions; multi-byte DDC/CI is rejected.
- Audio disable intentionally keeps some packets active for compatibility; behavior is policy-heavy and sink-dependent.
- Several behaviors depend on platform PHY ops correctness; the bridge library does not validate much beyond mandatory callbacks.

Study notes:
- Read this file as four modules: bridge enable/EDID/infoframes, audio, internal I2C, optional CEC.
- `bridge.driver_private = hdmi` is used heavily; unlike some older bridge drivers, many callbacks recover state through that field rather than `container_of`.

## `sources/bpf-next/drivers/gpu/drm/bridge/synopsys/dw-hdmi-qp.h`
Purpose: register/bitfield definition header for the DW HDMI QP transmitter block.

Important symbols/configuration:
- Extensive MMIO map for reset, timers, I2C/DDC, SCDC, video/audio interfaces, packet scheduler, audio packetizer, CEC, eARC RX, and interrupt units.
- Bitfield helpers used directly by `dw-hdmi-qp.c`, including:
  - audio interface selection and format masks,
  - packet scheduler enables,
  - I2C interrupt/status bits,
  - CEC TX/RX/IRQ bits,
  - DVI/FRL operation-mode flags.

Dependencies/integration:
- Internal ABI for the QP implementation; `dw-hdmi-qp.c` is effectively the consumer of this register map.
- Also encodes hardware feature presence hints such as `CONFIG_CEC` and `CONFIG_AUD_UD` bits in `CONFIG_REG`.

Risks:
- Header is large and hardware-specific; any register definition error would silently affect multiple subsystems.
- No inline documentation beyond naming, so cross-checking against hardware manuals is important when extending behavior.

Study notes:
- Best used as a reference while reading `dw-hdmi-qp.c`; the C file’s logic maps almost one-to-one onto these register groups.
