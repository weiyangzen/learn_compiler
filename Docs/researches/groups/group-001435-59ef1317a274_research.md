## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.c`
- Purpose: generic DDC transport layer for I2C-over-DDC, AUX, SCDC, and a small amount of retimer/vendor-AUX access; file comment explicitly excludes higher-level detection/training policy.
- Important symbols: `ddc_service_construct()` builds `ddc_service` from BIOS GPIO/I2C data; `link_query_ddc_data()` is the main read/write entry point; `submit_aux_command()` chunks AUX payloads at `DEFAULT_AUX_MAX_DATA_SIZE`; `try_to_configure_aux_timeout()` programs engine timeout and applies a fixed-VS workaround.
- Configuration/constants: `EDID_SEGMENT_SIZE`, defer-delay constants, `DP_TRANSLATOR_DELAY`, and hard-coded branch identifiers (`DpVga`, `m2DVIa`, `3393N2`) drive device-specific AUX delay behavior.
- Dependencies: BIOS I2C info (`dc_bios->funcs->get_i2c_info`), GPIO DDC creation/destruction, `dm_helpers_submit_i2c()`, DCE AUX transfer helpers, and DPCD helpers such as `core_link_write_dpcd()`.
- Integration role: all higher DP capability probing, SCDC writes, and many DPCD/AUX flows depend on this layer to choose between native I2C and AUX transport and to preserve transaction semantics like `mot`.
- Risks/study notes: behavior is highly workaround-heavy and device-ID-driven; `memcmp(..., sizeof(branch_dev_name))` compares full fixed-size buffers; timeout and defer handling differ for legacy DDC vs DMUB AUX; SCDC reads intentionally discard some values, so this file mostly performs side effects rather than validation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_ddc.h`
- Purpose: public interface for the DDC/AUX service layer.
- Important exports: lifecycle (`link_create_ddc_service`, `link_destroy_ddc_service`), transport control (`set_ddc_transaction_type`, `link_query_ddc_data`, `link_aux_transfer_with_retries_no_mutex`, `link_aux_transfer_raw`), retimer helpers, SCDC helpers, and `try_to_configure_aux_timeout()`.
- Configuration/constants: defines AUX timeout defaults, defer-delay workarounds, and `EDID_SEGMENT_SIZE`; these constants are consumed directly by the `.c` implementation.
- Dependencies: only includes `link_service.h`, so the header is positioned as a shared protocol-facing API rather than a hardware-specific one.
- Integration role: this is the protocol boundary used by DP capability detection, training, HDMI SCDC management, and any code needing raw DDC pin access.
- Risks/study notes: header comment warns `link_aux_transfer_with_retries_no_mutex()` requires DM-side mutexing, so callers must understand locking context.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.c`
- Purpose: central DP/eDP capability discovery and link-cap decision engine: reads DPCD, interprets dongles/LTTPRs/cables/DSC/FEC/Replay/USB4 tunneling, and computes reported/verified/max link settings.
- Important symbols: `retrieve_link_cap()` is the main capability read path; `detect_dp_sink_caps()`/`detect_edp_sink_caps()` expose it; `dp_get_max_link_cap()`, `link_decide_link_settings()`, `decide_fallback_link_setting()`, and `dp_verify_link_cap_with_retries()` convert raw caps into operational settings.
- Dependencies: heavily coupled to `link_ddc`, `link_dpcd`, `link_dp_dpia`, `link_dp_phy`, `link_dp_training`, IRQ helpers, encoder/resource lookup, DMUB cable-ID queries, and eDP helpers.
- Integration role: populates `link->dpcd_caps`, `reported_link_cap`, `verified_link_cap`, `wa_flags`, and dongle/cable/tunnel state that downstream training, FEC enablement, IRQ handling, and mode validation consume.
- Configuration/workarounds: many policy gates live off `link->dc->debug` and chip caps, including LTTPR mode behavior, UHBR disabling, TBT3 USB4 quirk handling, fixed-VS retimer assumptions, and MacBook sink quirks.
- Risks/study notes: this file mixes raw capability reads with policy overrides and board-specific quirks, so “capability” here is not purely sink-reported; fallback search skips some obscure rates intentionally; USB4/DPIA bandwidth allocation can override LTTPR-derived max lane/rate.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_capability.h`
- Purpose: public API for DP capability detection, link-cap computation, fallback selection, and related helpers.
- Important exports: sink-cap detection, verified/max link-cap accessors, FEC/LTTPR helpers, link-setting decision, link verification with retries, cable-ID writeback, and eDP ALPM query.
- Dependencies: only `link_service.h`, keeping the interface surface broad but lightweight.
- Integration role: this header is the main entry point for other link-management code to consume capabilities without directly dereferencing `dc_link` internals, matching the file policy comment in the `.c`.
- Risks/study notes: the interface still exposes many helpers operating directly on `dc_link`, so encapsulation is advisory rather than strict.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.c`
- Purpose: USB4/DPIA-specific DPCD capability discovery and HPD querying.
- Important symbols: `dpcd_get_tunneling_device_data()` reads tunneling capability, adapter info, bandwidth-allocation support, and router topology; `dpia_query_hpd_status()` asks DMUB for HPD state; `link_decide_dp_tunnel_settings()` maps link state into per-stream tunnel settings.
- Dependencies: DPCD helpers, DMUB command transport, `dm_helpers`, link training headers, and USB4-related DPCD definitions.
- Integration role: fills `link->dpcd_caps.usb4_dp_tun_info` and converts that state into tunnel/bandwidth-allocation policy used by capability detection, IRQ handling, and validation.
- Risks/study notes: DPCD addresses are locally defined because upstream helpers lacked them; the function partially succeeds by updating some fields before later reads fail, so callers must trust the returned `dc_status`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia.h`
- Purpose: public API for USB4 DP tunneling support.
- Important exports: `dpcd_get_tunneling_device_data()`, `dpia_query_hpd_status()`, and `link_decide_dp_tunnel_settings()`.
- Dependencies: `link_service.h` only.
- Integration role: isolates USB4/DPIA concerns from the generic DP capability and stream setup code.
- Risks/study notes: the header documents policy-level intent, but actual field semantics live in `dc_link`/DPCD unions outside this subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.c`
- Purpose: USB4 DPIA bandwidth-allocation control and validation.
- Important symbols: `link_dpia_enable_usb4_dp_bw_alloc_mode()` enables allocation mode and seeds state from DPCD; `link_dp_dpia_allocate_usb4_bandwidth_for_stream()` and `dpia_handle_usb4_bandwidth_allocation_for_link()` request bandwidth; `link_dp_dpia_handle_bw_alloc_status()` processes IRQ status bits; `link_dpia_validate_dp_tunnel_bandwidth()` aggregates per-router demand.
- Configuration/constants: `Kbps_TO_Gbps`, `MST_TIME_SLOT_COUNT`, and granularity mappings (`0.25/0.5/1 Gbps`) define all bandwidth rounding logic.
- Dependencies: DPCD helpers plus link capability fields populated by tunneling discovery; MST overhead logic depends on current link cap and encoding.
- Integration role: augments `link->dpia_bw_alloc_config`, influences reported link caps for DPIA, and provides the bandwidth validation path used before stream allocation across shared USB4 routers.
- Risks/study notes: arithmetic is intentionally rounded up to granularity, so requested vs allocated bandwidth can diverge; unplug path hard-resets state; aggregation assumes CM/router identity via `cm_id` and treats “remaining BW” as max across DPIAs on the same router.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_dpia_bw.h`
- Purpose: public interface for USB4 bandwidth allocation and validation.
- Important exports: enable mode, allocate per-stream BW, handle link-level plug/unplug allocation, compute DP overhead, handle status IRQs, and validate aggregated tunnel bandwidth.
- Important types: `usb4_router_validation_set` captures the per-router aggregation model used by validation.
- Dependencies: `link_service.h`.
- Integration role: shared contract between IRQ handling, stream validation, and DPIA setup.
- Risks/study notes: comments describe expected behavior clearly; actual persistence and synchronization live in `dc_link` state, not in this interface.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.c`
- Purpose: DP short-pulse HPD / RX IRQ handling, including link-loss detection, PSR/Replay error recovery, MST message deferral, and USB4 tunneling IRQ dispatch.
- Important symbols: `dp_read_hpd_rx_irq_data()` reads sink IRQ/DPCD status, with special handling for DP 1.4 ESI space; `dp_parse_link_loss_status()` inspects lane/alignment bits; `dp_handle_hpd_rx_irq()` is the top-level dispatcher; `dp_handle_link_loss()` retrains by toggling DPMS on affected pipes.
- Dependencies: DPCD helpers, training/capability helpers, eDP panel control, Replay helpers, link DPMS, DM helpers, and DPIA bandwidth-allocation IRQ handling.
- Integration role: bridges hardware IRQ state to DC actions such as automated-test handling, retraining, replay re-enable, downstream-port redetection, and USB4 bandwidth status acknowledgment.
- Risks/study notes: correctness depends on current `link->cur_link_settings`; deferred handling can leave “has_left_work”; DP 1.4 has a workaround to reread `DPCD 204h`; link-loss handling reuses DPMS sequencing rather than a dedicated fast retrain path.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_irq_handler.h`
- Purpose: public API for DP RX IRQ parsing and handling.
- Important exports: lane-status parsing, IRQ-data readout, HPD policy gating, top-level HPD RX handler, and explicit link-loss handler.
- Dependencies: `link_service.h`.
- Integration role: used by external hotplug/event code to delegate DP-specific short-pulse semantics into this protocol layer.
- Risks/study notes: minimal API surface; most behavior is stateful on `dc_link` and current training state.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.c`
- Purpose: setup and runtime control for panel replay, covering both VESA Panel Replay and AMD FreeSync Replay paths.
- Important symbols: `dp_setup_replay()` selects replay flavor; `dp_setup_panel_replay()` programs DPCD replay/alpm/frame-skip registers and copies settings into DMUB; `dp_pr_enable()`, `dp_pr_copy_settings()`, `dp_pr_update_state()`, `dp_pr_set_general_cmd()`, and `dp_pr_get_state()` are DMUB-facing control/query helpers.
- Dependencies: eDP panel control, DPCD/DM helper access, DMUB service, and `dmub_replay` command structures; also scans `dc->current_state->res_ctx.pipe_ctx[]` to derive stream/timing instances.
- Integration role: turns capability data already stored on `link->dpcd_caps` and `link->replay_settings.config` into sink DPCD programming plus DMUB configuration for runtime replay control.
- Risks/study notes: only DP SST is supported in visible code; many behaviors depend on finding exactly one matching pipe context; `dp_pr_get_state()` busy-retries up to 1000 GPINT reads and asserts on failure.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_panel_replay.h`
- Purpose: public API for replay setup and DMUB-backed replay commands.
- Important exports: setup, panel-instance lookup, enable toggle, settings copy, update/general commands, and state query.
- Dependencies: `link_service.h`.
- Integration role: used by IRQ/error recovery and stream-setup code to manage replay without embedding DMUB details everywhere.
- Risks/study notes: API is thin and assumes callers already initialized `link->replay_settings.config`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.c`
- Purpose: low-level DP PHY state management: power state DPCD writes, enable/disable output, lane-drive programming, and FEC readiness/enablement.
- Important symbols: `dp_enable_link_phy()` updates `link->cur_link_settings`, calls HWSS enable, then powers up RX; `dp_disable_link_phy()` may power down RX and clears current settings; `dp_set_hw_lane_settings()` pushes drive settings through link-HWSS; `dp_set_fec_ready()` and `dp_set_fec_enable()` coordinate DPCD and encoder-side FEC state.
- Dependencies: DPCD helpers, training helpers, capability/FEC policy, clock manager notification, resource/encoder lookup, and board workarounds in `link->wa_flags`.
- Integration role: this is the narrow point where abstract training decisions become actual hardware output state and corresponding sink-side DPCD state.
- Risks/study notes: power-down is suppressed by several flags (`dp_keep_receiver_powered`, implicit eDP power control skip, disconnected link type); `dp_set_hw_lane_settings()` has special handling for fixed-VS chips and LTTPR offsets.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_phy.h`
- Purpose: public API for PHY control and FEC state transitions.
- Important exports: enable/disable PHY, program lane settings/drive settings, set FEC ready/enable, and write sink RX power control.
- Dependencies: `link_service.h`.
- Integration role: consumed by capability verification, training, and commit-time link programming.
- Risks/study notes: header itself is straightforward; semantics around state mutation live entirely in the `.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.c`
- Purpose: generic top-level DP training orchestration, shared helpers for 8b/10b and 128b/132b flows, LTTPR configuration, DPCD programming, lane-adjust interpretation, and retry/fallback policy.
- Important symbols: `dp_perform_link_training()` is the central sequence; `perform_link_training_with_retries()` wraps retries and optional fallback; helper set includes `dpcd_set_link_settings()`, `dpcd_set_lt_pattern_and_lane_settings()`, `dp_get_lane_status_and_lane_adjust()`, `override_training_settings()`, `dp_transition_to_video_idle()`, and LTTPR mode configuration.
- Dependencies: subtype trainers (`8b_10b`, `128b_132b`, auxless, DPIA, fixed-VS retimer), PHY helpers, capability/fallback helpers, eDP control, link detection/validation, encoder/resource lookup, and DM helpers.
- Integration role: this file is the coordination layer between policy (`link_dp_capability.c`), hardware programming (`link_dp_phy.c`), and encoding-specific training engines.
- Configuration/workarounds: respects preferred training overrides, forced FFE/drive settings, LTTPR debug overrides, USB4 DPIA special flows, ASSR/panel mode, POST_LT_ADJ_REQ handling, and fallback bandwidth checks against stream timing.
- Risks/study notes: training state mutates both hardware and sink DPCD in tightly ordered steps; some paths retry without fallback, others lower bandwidth; typoed helper name `dp_check_dpcd_reqeust_status` suggests long-lived API compatibility rather than cleanup.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training.h`
- Purpose: public API for training orchestration plus many shared helpers used by encoding-specific submodules.
- Important exports: full training entry points, DPCD write/read helpers, LTTPR configuration, training-setting construction, lane-status predicates, logging, AUX interval translation, and utility conversions.
- Dependencies: `link_service.h`.
- Integration role: this header is the common contract binding generic training logic, encoding-specific trainers, and higher-level commit/detection code.
- Risks/study notes: interface is broad and exposes many low-level helpers, which increases cross-file coupling.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.c`
- Purpose: DP 2.x 128b/132b-specific training policy and sequence implementation.
- Important symbols: `dp_perform_128b_132b_link_training()` runs link-setting write, channel-EQ sequence, then CDS sequence; `decide_128b_132b_training_settings()` fills `link_training_settings`; `dp_decide_128b_132b_lttpr_mode()` chooses non-transparent LTTPR when repeaters exist.
- Dependencies: generic training helpers, legacy 8b/10b trainer for `legacy_dp2_lt`, PHY helpers, capability helpers, and DPCD register access.
- Integration role: plugged into generic training dispatch in `link_dp_training.c` whenever `link_rate` implies `DP_128b_132b_ENCODING`.
- Risks/study notes: training is sink-feedback-driven via `TX_FFE_PRESET_VALUE`; failure modes are more granular (`LT_FAILED`, max-loop, EQ timeout, CDS timeout); AUX read interval comes from dedicated DP2 register and can stretch to 256 ms.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/protocols/link_dp_training_128b_132b.h`
- Purpose: public interface for the DP 2.x 128b/132b training submodule.
- Important exports: run training, derive training settings, and choose LTTPR mode.
- Dependencies: includes `link_dp_training.h`, so it layers atop the generic training contract.
- Integration role: used by generic training code as the encoding-specific backend.
- Risks/study notes: intentionally small surface; most complexity remains in the implementation and shared training structures.
