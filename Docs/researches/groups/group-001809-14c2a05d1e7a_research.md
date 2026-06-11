## `sources/bpf-next/drivers/gpu/drm/tegra/dc.c`
Purpose: main Tegra display-controller/CRTC implementation for legacy DC and newer `nvdisplay` heads. It owns plane setup, atomic CRTC hooks, IRQ/stat handling, clocks/OPP, runtime PM, DT matching, and host1x client lifecycle.

Important symbols/configuration:
- Window programming path: `tegra_dc_setup_window()`, `compute_dda_inc()`, `compute_initial_dda()`, `tegra_plane_setup_blending[_legacy]()`.
- Plane validation/update: `tegra_plane_atomic_check()`, `tegra_plane_atomic_update()`, cursor-specific `tegra_cursor_atomic_*()`.
- CRTC flow: `tegra_crtc_atomic_enable()/disable()/begin()/flush()/check()`, `tegra_crtc_atomic_post_commit()`.
- Bandwidth/ICC logic: `tegra_crtc_calculate_memory_bandwidth()`, `tegra_crtc_update_memory_bandwidth()`.
- SoC tables: `tegra*_dc_soc_info`, window-group tables for Tegra186/194, `tegra_dc_of_match`.
- Debug/observability: debugfs `regs`, `crc`, `stats`; IRQ stats in `tegra_dc_irq()`.

Dependencies:
- Linux clock/reset/PM/OPP/interconnect/OF/platform APIs.
- DRM atomic, plane, CRTC, vblank, framebuffer helpers.
- Local Tegra DRM pieces from `dc.h`, `drm.h`, `gem.h`, `hub.h`, `plane.h`, plus RGB output hooks (`tegra_dc_rgb_*`).
- Host1x syncpoints and client suspend/resume.

Integration role:
- Creates primary/overlay/cursor planes and binds them to a DRM CRTC.
- Bridges encoder clock requirements via `tegra_dc_state_setup_clock()`, consumed by outputs like DSI.
- Cooperates with host1x and IOMMU attach/detach during init/exit.
- For nvdisplay, shared planes come from window groups rather than fixed legacy windows.

Risks:
- Hardware programming is heavily SoC-conditional; wrong `soc_info` flags alter blending, filtering, tiling, cursor, or interrupt behavior.
- Bandwidth accounting is subtle; overlap math assumes legacy max-3-plane topology and explicitly skips nvdisplay.
- Cursor async update path depends on exact state invariants and manual ACT/UPDATE writes.
- Several comments note hardware quirks/workarounds (`coupled_pm`, RGB power bits, block-linear filtering, vblank syncpoint limitations).

Study notes:
- Read as three layers: plane programming, CRTC atomic sequencing, then probe/runtime/SoC tables.
- `tegra_dc_window` is the staging struct translating DRM plane state into register writes.
- Legacy DC and nvdisplay share the file but diverge in shared planes, interrupts, cursor clipping, and register semantics.

## `sources/bpf-next/drivers/gpu/drm/tegra/dc.h`
Purpose: shared DC interface/header exposing controller state structs, SoC capability description, register accessors, window description, public helpers, and a large register/bitfield map.

Important symbols/configuration:
- Core structs: `tegra_dc_state`, `tegra_dc_stats`, `tegra_windowgroup_soc`, `tegra_dc_soc_info`, `tegra_dc`, `tegra_dc_window`.
- Public helpers: `tegra_dc_commit()`, `tegra_dc_state_setup_clock()`, `tegra_crtc_atomic_post_commit()`, RGB output entry points.
- Accessors: `tegra_dc_writel()`, `tegra_dc_readl()` with trace hooks.
- Capability flags in `tegra_dc_soc_info` drive almost all branching in `dc.c`.
- Extensive register definitions for DC command, display, blending, window, cursor, nvdisplay windowgroup/scaler state.

Dependencies:
- Linux `host1x`, DRM CRTC types, and local `drm.h`.

Integration role:
- Defines the ABI between `dc.c` and the rest of Tegra DRM, especially outputs and any code that programs clocks or inspects DC objects.
- Encodes the hardware register contract for both legacy DC and newer heads.

Risks:
- Register namespace mixes legacy and later-generation definitions in one header; misuse across SoCs is easy.
- Some macros include comments about Tegra186 width differences or special semantics; callers must honor those limits.
- Trace-wrapped MMIO helpers mean all direct access should go through these in visible code.

Study notes:
- `tegra_dc_soc_info` is the key map for understanding per-generation behavior.
- `TEGRA_DC_LEGACY_PLANES_NUM` explains why some bandwidth code caps at 7 bits even though typical legacy usage is 3 windows plus cursor.

## `sources/bpf-next/drivers/gpu/drm/tegra/dp.c`
Purpose: generic DisplayPort/eDP link capability parsing, link configuration, rate bookkeeping, and full/fast link training logic used by Tegra DP outputs.

Important symbols/configuration:
- Link capability/reset helpers: `drm_dp_link_caps_reset()`, `drm_dp_link_reset()`, `drm_dp_link_caps_copy()`.
- Rate management: `drm_dp_link_add_rate()`, `drm_dp_link_remove_rate()`, `drm_dp_link_update_rates()`.
- Sink probing/config: `drm_dp_link_probe()`, `drm_dp_link_configure()`, `drm_dp_link_choose()`.
- Training state machine: `drm_dp_link_train_init()`, `drm_dp_link_train()`, plus internal clock-recovery/equalization helpers.
- eDP handling: parses `DP_EDP_DPCD_REV`, `DP_SUPPORTED_LINK_RATES`, alternate scrambler reset.

Dependencies:
- DRM DP helper/DPCD APIs and DRM mode/display info.
- `dp.h` local types and ops callbacks.

Integration role:
- Abstracts common DP training away from a controller-specific SOR/encoder implementation.
- Uses `drm_dp_link_ops` callbacks so hardware-specific code can apply electrical/training settings before DPCD writes.

Risks:
- `drm_dp_link_train()` checks `drm_dp_link_train_valid()` immediately after `drm_dp_link_train_init()`, so fast training is effectively unreachable from this call path because the freshly reset state is invalid.
- `drm_dp_link_choose()` only considers fixed rates `{162000, 270000, 540000}` and ignores `link->rates[]` gathered from eDP 1.4 supported-link-rates.
- `drm_dp_link_probe()` ignores `drm_dp_link_add_rate()` return codes, so duplicate/full-table conditions are silently dropped.

Study notes:
- The file separates sink capability discovery from the actual training loop cleanly.
- Training requests and sink adjustments are stored per lane in `drm_dp_link_train_set`; callbacks must program hardware from that structure.

## `sources/bpf-next/drivers/gpu/drm/tegra/dp.h`
Purpose: type definitions and public API for Tegra’s generic DP link/training helper layer.

Important symbols/configuration:
- Capability/state structs: `drm_dp_link_caps`, `drm_dp_link_train_set`, `drm_dp_link_train`, `drm_dp_link`.
- Hardware hook interface: `drm_dp_link_ops` with `apply_training` and `configure`.
- Bitfield helpers: `DP_TRAIN_VOLTAGE_SWING_LEVEL`, `DP_TRAIN_PRE_EMPHASIS_LEVEL`, `DP_LANE_POST_CURSOR`.
- Public APIs for rate management, probing/configuration, mode choice, and training.

Dependencies:
- Linux types and forward declarations for DRM DP aux/mode/info types.

Integration role:
- Serves as the contract between controller-specific DP code and the reusable logic in `dp.c`.
- `drm_dp_link` owns both discovered sink caps and active training/configuration state.

Risks:
- API exposes mutable `train` state directly; callers can invalidate assumptions if they modify it between probe/configure/train phases.
- The comments document `rates[]` as eDP 1.4-specific extra rates, but `dp.c` mode selection currently does not consume them.

Study notes:
- Read `drm_dp_link` as the persistent object; `drm_dp_link_train` is the transient training sub-state.
- `ops` and `aux` must be populated by the embedding driver before training/configuration calls.

## `sources/bpf-next/drivers/gpu/drm/tegra/dpaux.c`
Purpose: Tegra DPAUX controller driver implementing DP AUX transfers, HPD IRQ handling, pad mux/power control, pinctrl glue, runtime PM, and attach/detach helpers for Tegra outputs.

Important symbols/configuration:
- Core struct: `tegra_dpaux` wraps `drm_dp_aux`, MMIO, clocks/reset/regulator, work item, and optional pinctrl registration.
- AUX transfer path: `tegra_dpaux_transfer()`, `tegra_dpaux_write_fifo()`, `tegra_dpaux_read_fifo()`.
- HPD/IRQ path: `tegra_dpaux_irq()`, deferred `tegra_dpaux_hotplug()`.
- Pad control: `tegra_dpaux_pad_config()`, `tegra_dpaux_pad_power_up()/down()`.
- External integration helpers: `drm_dp_aux_find_by_of_node()`, `drm_dp_aux_attach()/detach()/detect()/enable()/disable()`.

Dependencies:
- Linux clk/reset/regulator/PM/workqueue/pinctrl/platform APIs.
- DRM DP AUX core, AUX bus population, panel/connector hotplug helper.
- Local `dp.h`, `dpaux.h`, `drm.h`, `trace.h`.

Integration role:
- Supplies the physical AUX channel object used by DP/eDP output code.
- Maintains a global list keyed by OF node so outputs can discover the right AUX controller.
- Supports dual use of pads: default I2C mode for HDMI DDC, AUX mode when DP is active.

Risks:
- In `tegra_dpaux_transfer()`, readback handling tests `msg->reply == DP_AUX_NATIVE_REPLY_ACK` before `msg->reply` is assigned from hardware `reply`; that condition likely uses stale input state.
- Probe uses `pm_runtime_get_sync()` without checking its return value.
- `drm_dp_aux_attach()` enables panel regulator before repeated detect polling, but timeout/error exits do not visibly undo that enable.
- `drm_dp_aux_detach()` clears `output` only in the panel-present branch, so non-panel users leave `dpaux->output` stale.

Study notes:
- The driver is both a low-level MMIO AUX transport and a system integration point for HPD/pad muxing.
- The 16-byte FIFO limit is hard enforced; larger AUX payloads rely on upper-layer chunking.

## `sources/bpf-next/drivers/gpu/drm/tegra/dpaux.h`
Purpose: register and bitfield definitions for the Tegra DPAUX controller.

Important symbols/configuration:
- Interrupt registers/bits: `DPAUX_INTR_*`.
- AUX transaction registers: `DPAUX_DP_AUXADDR`, `DPAUX_DP_AUXCTL`, `DPAUX_DP_AUXSTAT`, FIFO windows.
- HPD config/status bits.
- Hybrid pad control bits for AUX/I2C muxing and electrical tuning.

Dependencies:
- None beyond inclusion by implementation files.

Integration role:
- Pure hardware description consumed by `dpaux.c`.

Risks:
- Command/reply encodings are opaque; any misuse in `dpaux.c` directly corrupts AUX semantics.
- Register offsets are sparse and many are word-addressed, matching the shift-by-2 MMIO access pattern in implementation.

Study notes:
- The pad-control macros line up directly with the SoC tuning values (`cmh`, `drvz`, `drvi`) selected in `dpaux.c`.

## `sources/bpf-next/drivers/gpu/drm/tegra/drm.c`
Purpose: top-level Tegra DRM driver: DRM device creation, mode-config setup, atomic commit orchestration, host1x/IOMMU integration, client registration, memory carveout management, file/context lifetime, legacy staging ioctls, and module init/registration.

Important symbols/configuration:
- Atomic path: `tegra_atomic_check()`, `tegra_atomic_commit_tail()`, `tegra_atomic_post_commit()`.
- DRM file/context lifetime: `tegra_drm_open()`, `tegra_drm_postclose()`, `tegra_drm_context_free()`.
- Submission path: `tegra_drm_submit()`, `host1x_reloc_copy_from_user()`.
- IOMMU helpers: `host1x_client_iommu_attach()/detach()`, `tegra_drm_alloc()/free()`, `host1x_drm_wants_iommu()`.
- Probe/remove/shutdown: `host1x_drm_probe()/remove()/shutdown()`.
- Driver tables: `host1x_drm_subdevs`, `drivers[]`, `tegra_drm_driver`.

Dependencies:
- Linux host1x, IOMMU, PM, platform, aperture removal.
- DRM core/atomic/GEM/prime/debugfs/fb/vblank APIs.
- Local display hub/DC/GEM/UAPI helpers from `dc.h`, `drm.h`, `gem.h`, `uapi.h`.

Integration role:
- Central coordinator joining display and accelerator subdrivers under one DRM device.
- Registers host1x and platform subdrivers, exposes render + modeset features, and allocates shared IOMMU/carveout state for clients.

Risks:
- `tegra_atomic_commit_tail()` has separate hub/non-hub paths; correctness depends on matching hardware topology.
- Submission validation is careful about gather/reloc alignment and bounds, but legacy staging ioctls expand surface area considerably.
- IOMMU policy is nuanced; mixed explicit/shared DMA mappings can be fragile across SoC generations.
- Several cleanup paths are deep and conditional; resource ordering matters.

Study notes:
- Read probe in phases: allocate DRM/tegra state, init mode_config/polling, init host1x subdevices, then finalize IOMMU/carveout/display hub and register DRM.
- The staging ioctl block is effectively a legacy UAPI compatibility layer around host1x jobs and Tegra GEM metadata.

## `sources/bpf-next/drivers/gpu/drm/tegra/drm.h`
Purpose: shared Tegra DRM internal header defining top-level driver state, client/context abstractions, output abstraction, cross-file helper prototypes, and exported subdriver symbols.

Important symbols/configuration:
- Core state: `tegra_drm`, including optional shared IOMMU domain, `drm_mm`, carveout `iova_domain`, client list, masks, pitch alignment, CRTC count, optional display hub.
- Submission abstractions: `tegra_drm_context`, `tegra_drm_client`, `tegra_drm_client_ops`.
- Output abstraction: `tegra_output` with bridge/panel/DDC/EDID/HPD, encoder, connector.
- Public helpers for output probing/init, AUX control, framebuffer helpers, DRM client registration.

Dependencies:
- Linux host1x/iova/gpio, DRM atomic/bridge/encoder/probe helper, Tegra UAPI, local GEM/hub/trace headers.

Integration role:
- Shared contract across `drm.c`, `dc.c`, `dpaux.c`, `dsi.c`, and other subdrivers not shown.
- `tegra_output` is the common encoder/connector wrapper used by DSI/HDMI/DP-style outputs.

Risks:
- Many pointers are optional and topology-dependent (`domain`, `hub`, `panel`, `bridge`, `shared_channel`); call sites must test them consistently.
- Internal helpers expose low-level memory/context behavior to multiple clients, so misuse can break IOMMU or submission state.

Study notes:
- `tegra_drm_client_ops` is the main extensibility seam for accelerator/display engines to plug into the generic submission framework.
- `tegra_output` intentionally merges DRM objects with Tegra-specific transport details.

## `sources/bpf-next/drivers/gpu/drm/tegra/dsi.c`
Purpose: Tegra MIPI DSI host/output driver. It implements connector/encoder glue, ganged dual-DSI support, mode-to-clock/timing translation, host packet transfer, pad calibration, runtime PM, and host1x client integration.

Important symbols/configuration:
- Connector state extension: `tegra_dsi_state` stores D-PHY timing, clocks, refresh, lane count, format, mul/div.
- Enable/disable path: `tegra_dsi_encoder_enable()/disable()`, with `tegra_dsi_prepare()/unprepare()`.
- Mode/config translation: `tegra_dsi_get_muldiv()`, `tegra_dsi_get_format()`, `tegra_dsi_configure()`, `tegra_dsi_encoder_atomic_check()`.
- PHY/pad control: `tegra_dsi_set_phy_timing()`, `tegra_dsi_pad_calibrate()`, `tegra_dsi_set_timeout()`.
- Host transfer path: `tegra_dsi_host_transfer()`, `tegra_dsi_transmit()`, `tegra_dsi_wait_for_response()`, `tegra_dsi_read_response()`.
- Ganged mode: `tegra_dsi_ganged_probe()`, `tegra_dsi_ganged_setup()`, master/slave fields.

Dependencies:
- Linux clk/reset/regulator/PM/host1x/OF/platform and Tegra MIPI calibration APIs.
- DRM atomic/debugfs/panel/simple-kms, MIPI DSI core, MIPI D-PHY timing helpers.
- Local `dc.h`, `drm.h`, `dsi.h`, `mipi-phy.h`, `trace.h`.

Integration role:
- Acts as both a DRM output (`tegra_output`) and a `mipi_dsi_host`.
- Uses `tegra_dc_state_setup_clock()` to push encoder-derived PLL/divider requirements into the DC CRTC state.
- Controls DC-side `DSI_ENABLE` bit when enabling/disabling the transport.

Risks:
- `tegra_dsi_read_response()` inner copy loop appears to index `rx[j + k]` after already offsetting `rx = msg->rx_buf + j`; that likely double-applies the offset and can corrupt reads.
- `tegra_dsi_host_transfer()` powers/enables the block for each transfer and relies on FIFO reset/status clearing; error handling is timing-sensitive.
- Ganged mode assumes symmetric left-right split in multiple places.
- Several enable/disable steps recurse into `slave`; ordering bugs would affect dual-channel panels.

Study notes:
- The atomic-check path is the best place to understand the math: pixel clock -> byte clock -> bit clock -> D-PHY timing -> DC divider.
- Packet-sequence tables encode Tegra’s hardware video/command-mode scheduling and are central to scanout behavior.

## `sources/bpf-next/drivers/gpu/drm/tegra/dsi.h`
Purpose: Tegra DSI register definitions, timing/packet macros, and the small enum mapping pixel formats to hardware `DSI_CONTROL_FORMAT`.

Important symbols/configuration:
- Register/bitfield map for power, host control, control, trigger, status, packet sequencing, timing, pad control, ganged mode.
- Timing helper macro: `DSI_TIMING_FIELD(value, period, hwinc)`.
- Format enum: `enum tegra_dsi_format` with `16P`, `18NP`, `18P`, `24P`.

Dependencies:
- None beyond inclusion by `dsi.c`.

Integration role:
- Hardware description layer for all MMIO programming in `dsi.c`.

Risks:
- Most fields are literal hardware encodings; mismatched use with video vs host mode or single vs ganged mode will break transfer/display behavior.
- `DSI_TIMING_FIELD` embeds hardware-specific decrement semantics via `hwinc`; callers must supply the right offset.

Study notes:
- `dsi.c` uses these macros very directly, so the header is worth reading alongside the configuration functions rather than in isolation.
