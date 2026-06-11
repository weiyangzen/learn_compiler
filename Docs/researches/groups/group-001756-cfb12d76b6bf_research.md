## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.c`
- Purpose: main OMAP MIPI DSI host/bridge driver. It owns register access, IRQ dispatch, PLL/CIO/protocol bring-up, VC packet I/O, display update flow, DRM bridge hooks, and platform/component lifecycle.
- Important symbols: `dsi_write_reg`/`dsi_read_reg`, `wait_for_bit_change`, ISR registration helpers, `omap_dsi_irq_handler`, `dsi_pll_enable`/`dsi_cio_init`/`dsi_proto_config`, `_omap_dsi_host_transfer`, `dsi_update_channel`, `__dsi_calc_config`, `dsi_bridge_*`, `omap_dsi_host_ops`, `omap_dsihw_driver`.
- Dependencies: Linux PM/runtime IRQ/regulator/gpio/regmap/component APIs; DRM MIPI DSI, bridge, panel APIs; DSS/DISPC helpers from `dss.h`/`omapdss.h`; register layout and state structs from `dsi.h`.
- Integration role: sits between MIPI DSI peripherals (`mipi_dsi_host`) and OMAP DSS/DRM output plumbing (`omap_dss_device`, `drm_bridge`). It also programs DSS clock source selection and DISPC timings during mode set / enable.
- Configuration surface: SoC-specific `dsi_of_data` tables select model, PLL limits, lane count behavior, pad muxing style, and quirks such as `DSI_QUIRK_PLL_PWR_BUG`, `DSI_QUIRK_GNQ`, `DSI_QUIRK_PHY_DCC`. DT endpoint `lanes` property drives lane mapping/polarity.
- Risks: many synchronous polling loops and `BUG()`/`WARN_ON()` paths; multiple delayed works/timers/IRQs can interact with enable/disable and TE handling; hard-coded timeouts and several “XXX/TODO/HACK” comments indicate fragile hardware sequencing; `dsi_bus_is_locked()` peeks at semaphore internals.
- Study notes: trace these paths first: attach (`omap_dsi_host_attach`) -> mode calc (`__dsi_calc_config`) -> enable (`dsi_enable`/`dsi_enable_video_output`), and command I/O (`omap_dsi_host_transfer` -> `_omap_dsi_host_transfer` -> VC send/read helpers). For command-mode screen updates, also follow `_dsi_update` and framedone/TE callbacks.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dsi.h`
- Purpose: DSI register definitions, interrupt bitfields, timing/config structs, quirk tables, and the large `struct dsi_data` state container used by `dsi.c`.
- Important symbols: `struct dsi_reg`, `DSI_REG(...)`, all `DSI_*` register macros, IRQ masks (`DSI_IRQ_*`, `DSI_VC_IRQ_*`, `DSI_CIO_IRQ_*`), mode/transfer enums, `struct omap_dss_dsi_videomode_timings`, `struct omap_dss_dsi_config`, `struct dsi_clk_calc_ctx`, `struct dsi_of_data`, `struct dsi_data`.
- Dependencies: DRM MIPI DSI types, core DSS clock/PLL types from `dss.h`, and Linux device/sync primitives embedded in `dsi_data`.
- Integration role: this is the ABI between DSI implementation code and the broader DSS subsystem: it defines how register blocks, clock calculations, VC state, IRQ tables, and output/bridge state are represented.
- Risks: `dsi_data` mixes runtime PM, IRQ, clocking, TE GPIO, workqueues, display mode state, and DRM output state in one struct, so lifetime/locking discipline matters. IRQ slot tables are fixed-size (`DSI_MAX_NR_ISRS = 2`), which constrains callback registration.
- Study notes: read this before `dsi.c`; the file explains the three register spaces (protocol/PHY/PLL), SoC quirk flags, and the data flow for clock calculation outputs.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.c`
- Purpose: top-level DSS hardware driver and component master. It manages DSS core registers, clock source muxing, feature tables per SoC, debugfs, runtime PM context save/restore, child-port initialization, and DRM platform device creation.
- Important symbols: `dss_select_dsi_clk_source`, `dss_select_lcd_clk_source`, `dss_div_calc`, `dss_runtime_get`/`put`, `dss_probe_hardware`, `dss_init_ports`, `dss_bind`/`unbind`, `omap_dss_init`/`exit`, and the `dss_features` tables (`omap24xx_dss_feats`, `omap44xx_dss_feats`, `dra7xx_dss_feats`, etc.).
- Dependencies: common clock, PM runtime, syscon/regmap, component framework, OF graph/device population, DSS port helpers (`dpi_*`, `sdi_*`), PLL helpers, and DISPC hooks.
- Integration role: central clock/router layer for display outputs. DSI and HDMI code call into it for clock source selection and PLL registration; it also discovers/hosts child display IP blocks and spawns the `omapdrm` platform device after components bind.
- Configuration surface: OF match tables plus `soc_device_match()` decide feature sets; optional `syscon-pll-ctrl` phandle provides extra PLL mux control; `reg-names` determines whether video PLL instances exist.
- Risks: clock mux rules are heavily SoC/channel-specific and partly enforced with `WARN_ON`/`BUG`; component probing intentionally skips `rfbi`, which is a functional workaround; runtime context save/restore only covers a small register subset.
- Study notes: the best reading order is feature tables -> clock selection helpers -> probe/bind path. When DSI/HDMI code changes clock parents, this file is the authority on what combinations are legal.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/dss.h`
- Purpose: shared DSS subsystem header for logging helpers, bitfield macros, model/clock/PLL enums, common clock/timing structs, `struct dss_device`, and public prototypes used across DSI/HDMI/DPI/DISPC code.
- Important symbols: `FLD_MASK`/`FLD_VAL`/`FLD_GET`/`FLD_MOD`, `enum dss_clk_source`, `struct dss_pll_clock_info`, `struct dss_pll_hw`, `struct dispc_clock_info`, `struct dss_lcd_mgr_config`, `struct dss_device`, and the function prototypes for DSS/PLL/DISPC services.
- Dependencies: `omapdss.h`, Linux IRQ types, and many subsystem-specific forward declarations.
- Integration role: common contract layer. `dsi.c`, `hdmi4.c`, and `hdmi4_core.c` all depend on these shared types and helper APIs for clocks, PLL programming, manager setup, and debugfs.
- Risks: many helpers are compile-time gated by Kconfig; callers must tolerate no-op inline stubs. Bitfield macros assume valid bit ranges and are used pervasively, so misuse is hard to detect.
- Study notes: this file is the map of subsystem boundaries. The public APIs reveal which responsibilities stay in DSS core versus per-output drivers.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi.h`
- Purpose: shared HDMI register definitions, enums, data structures, and helper prototypes covering wrapper, PLL, PHY, audio, and the top-level `struct omap_hdmi`.
- Important symbols: WP/PLL/PHY register offsets, IRQ bits (`HDMI_IRQ_*`), power enums (`hdmi_pll_pwr`, `hdmi_phy_pwr`), audio configuration structs, `struct hdmi_wp_data`, `struct hdmi_pll_data`, `struct hdmi_phy_data`, `struct hdmi_core_data`, `struct omap_hdmi`, and helper APIs like `hdmi_wp_*`, `hdmi_pll_*`, `hdmi_phy_*`.
- Dependencies: HDMI kernel headers, CEC, DRM bridge, audio glue, and shared DSS types from `dss.h`.
- Integration role: common interface for `hdmi4.c`, `hdmi4_core.c`, and CEC/audio helpers. It defines how the HDMI block is split into wrapper/core/PLL/PHY submodules.
- Risks: many fields in `struct omap_hdmi` are cross-cutting state guarded by different locks (`mutex` plus `audio_playing_lock`), so misuse can create ordering bugs. Register macros are raw offsets without typing.
- Study notes: pair this with `hdmi4.c` for lifecycle and `hdmi4_core.c` for programming details. The separation between WP, core, PLL, and PHY is central.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4.c`
- Purpose: OMAP4 HDMI output driver implementing runtime power control, IRQ handling, DRM bridge ops, HDMI audio platform-device glue, component bind/unbind, and probe/remove.
- Important symbols: `hdmi_power_on_core`, `hdmi_power_on_full`, `hdmi_irq_handler`, bridge ops (`hdmi4_bridge_*`), audio callbacks (`hdmi_audio_*`), `hdmi_audio_register`, `hdmi4_bind`, `hdmi4_probe`, and `omapdss_hdmi4hw_driver`.
- Dependencies: HDMI wrapper/core/CEC helpers, DSS clock/manager APIs, runtime PM/regulator/IRQ APIs, DRM atomic/EDID helpers, and the OMAP HDMI audio sidecar driver.
- Integration role: top-level orchestration layer for HDMI. It converts DRM enable/mode-set events into PLL/PHY/core programming and manager enablement, and exposes EDID/HPD/audio/CEC behavior.
- Risks: power sequencing spans regulator, PM runtime, PLL, PHY, and manager state; failures unwind through several layers. Audio and display state are partially split across mutex and spinlock domains. HPD IRQ handler contains recovery logic for simultaneous connect/disconnect.
- Study notes: follow bridge enable/disable first; that path shows the real operational ordering. EDID read is special because it can temporarily power the core without fully enabling display output.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.c`
- Purpose: OMAP4 HDMI CEC adapter implementation using the Linux CEC framework. Handles FIFO management, interrupt decoding, logical address programming, and transmit/receive paths.
- Important symbols: `hdmi4_cec_irq`, `hdmi_cec_received_msg`, `hdmi_cec_clear_tx_fifo`, `hdmi_cec_clear_rx_fifo`, `hdmi_cec_adap_enable`, `hdmi_cec_adap_log_addr`, `hdmi_cec_adap_transmit`, `hdmi4_cec_init`, `hdmi4_cec_set_phys_addr`.
- Dependencies: `cec_adapter` framework, HDMI core/WP register accessors, and core power helpers (`hdmi4_core_enable`/`disable`).
- Integration role: subordinate feature module invoked from the HDMI top-half IRQ (`hdmi_irq_handler`) and bound into the HDMI core during component bind. It depends on WP clock gating and core power being managed correctly.
- Risks: several FIFO clear/wait loops are busy-polling with fixed retry counts; transmit and receive operate directly on hardware FIFOs with minimal abstraction; CEC enable path also touches wrapper clocking and global IRQ mask state.
- Study notes: understand enable/disable first, then IRQ completion semantics. `cec_transmit_done()` status mapping shows how hardware interrupt bits are translated to framework-visible outcomes.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_cec.h`
- Purpose: small feature-gated public interface for HDMI4 CEC support.
- Important symbols: `hdmi4_cec_set_phys_addr`, `hdmi4_cec_irq`, `hdmi4_cec_init`, `hdmi4_cec_uninit`, plus `#ifdef CONFIG_OMAP4_DSS_HDMI_CEC` stub fallbacks.
- Dependencies: forward declarations only; real implementation lives in `hdmi4_cec.c`.
- Integration role: allows `hdmi4.c` to call into CEC support unconditionally while collapsing to no-ops when CEC is disabled in Kconfig.
- Risks: silent stub behavior means call sites must not assume CEC exists; feature absence is compile-time, not runtime-detectable here.
- Study notes: mostly useful to understand optionality and call surface, not behavior.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/dss/hdmi4_core.c`
- Purpose: HDMI core programming library for OMAP4-class hardware. Covers DDC/EDID reads, core reset and video configuration, infoframe programming, audio configuration/start/stop, register dumping, and SoC feature discovery.
- Important symbols: `hdmi4_core_ddc_init`, `hdmi4_core_ddc_read`, `hdmi4_core_powerdown_disable`, `hdmi4_configure`, `hdmi4_audio_config`, `hdmi4_audio_start`/`stop`, `hdmi4_core_dump`, `hdmi4_core_init`.
- Dependencies: low-level HDMI register definitions/macros from `hdmi.h`/`hdmi4_core.h`, ALSA IEC958/CEA audio metadata, and SoC matching.
- Integration role: called by `hdmi4.c` to perform the actual core-side programming once wrapper/PLL/PHY/power are ready. It also provides the DDC backend used by bridge EDID reading.
- Configuration surface: `hdmi4_features` chosen via `soc_device_match()` control whether CTS is software-driven and whether audio uses MCLK; audio behavior is derived from IEC60958 and CEA infoframe fields supplied by upper layers.
- Risks: DDC is synchronous and polling-heavy; audio setup mutates the caller-provided CEA infoframe channel count in-place for >2-channel cases; multiple magic register values are encoded directly from hardware expectations.
- Study notes: read `hdmi4_configure()` for video path and `hdmi4_audio_config()` for audio path. This file is the best place to see how abstract mode/audio data is translated into hardware register programming.
