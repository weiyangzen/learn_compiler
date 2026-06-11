## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.c`
- Purpose: baseline DIO `link_hwss` implementation for classic DIG/DIO links, covering stream encoder setup/reset, stream attributes, DP link PHY control, MST allocation programming, and audio packet setup.
- Important symbols: `setup_dio_stream_encoder`, `reset_dio_stream_encoder`, `setup_dio_stream_attribute`, DP helpers like `enable_dio_dp_link_output`, `set_dio_dp_link_test_pattern`, and the exported singleton `dio_link_hwss`.
- Dependencies: heavily uses function-pointer vtables on `stream_encoder`, `link_encoder`, and `link->dc->link_srv`; selection of encoder depends on `config.unify_link_enc_assignment` and `link_enc_cfg_get_link_enc`.
- Integration role: this is the default HWSS backend returned by `get_dio_link_hwss()` and guarded by `can_use_dio_link_hwss()`, so higher-level link code can drive many signal types through one interface.
- Risks: many calls assume nested pointers and vtable entries exist; some operations check optional callbacks, others do not. DP tracing side effects are embedded in sequencing and are easy to break if reordered.
- Study notes: pay attention to signal-dependent branches: DP traces, non-RGB BE/FE connection, MST allocation table updates, and DP-vs-HDMI/DVI/LVDS audio/attribute handling.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio.h`
- Purpose: public declarations for the DIO HWSS implementation and its helper entry points.
- Important symbols: `get_dio_link_hwss`, `can_use_dio_link_hwss`, stream setup/reset APIs, DP test/lane/allocation helpers, and audio helpers.
- Dependencies: includes `link_hwss.h` and `link_service.h`, exposing types like `pipe_ctx`, `dc_link`, `link_resource`, and lane/allocation structs.
- Integration role: header consumed by other HWSS variants that reuse DIO behavior and override only selected callbacks.
- Risks: interface is broad and low-level; callers need consistent `pipe_ctx`/`link_res` population or the underlying implementation will dereference invalid resources.
- Study notes: this header effectively defines the common contract for non-HPO DP/TMDS-style link sequencing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.c`
- Purpose: specialized DIO HWSS for links behind a fixed-VS/PE retimer, adding vendor retimer programming around DP link output and test patterns.
- Important symbols: `dp_dio_fixed_vs_pe_retimer_lane_cfg_to_hw_cfg`, `dp_dio_fixed_vs_pe_retimer_exit_manual_automation`, override path `set_dio_fixed_vs_pe_retimer_dp_link_test_pattern_override`, and alternate singleton `dio_fixed_vs_pe_retimer_link_hwss`.
- Dependencies: reuses base DIO helpers from `link_hwss_dio.c`, uses `link_srv->configure_fixed_vs_pe_retimer`, and gates behavior on `DP_128b_132b_SUPPORTED`.
- Integration role: selected when `requires_fixed_vs_pe_retimer_dio_link_hwss()` matches `chip_caps`; it preserves normal DIO sequencing but injects retimer-specific register writes.
- Risks: vendor command streams are opaque magic byte arrays; correctness depends on exact ordering and current test-pattern state. A `TODO` notes USB-C orientation is ignored in lane config.
- Study notes: the override only handles `DP_TEST_PATTERN_80BIT_CUSTOM` with a hard-coded custom pattern and `DP_TEST_PATTERN_D102`; everything else falls back to plain DIO behavior.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dio_fixed_vs_pe_retimer.h`
- Purpose: declarations for the fixed-VS/PE retimer DIO specialization.
- Important symbols: retimer lane mapping/programming helpers, `requires_fixed_vs_pe_retimer_dio_link_hwss`, and `get_dio_fixed_vs_pe_retimer_link_hwss`.
- Dependencies: includes `link_service.h` for core link types.
- Integration role: lets selection code detect this hardware path and obtain the specialized `link_hwss`.
- Risks: declares `dp_dio_fixed_vs_pe_retimer_get_lttpr_write_address`, but no implementation is visible in the provided subset.
- Study notes: the API surface is intentionally small; most functionality is still inherited from generic DIO HWSS.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.c`
- Purpose: HWSS variant for USB4 DPIA/tunneled DP links, with custom output enable/disable and MST slot synchronization through DMUB.
- Important symbols: `update_dpia_stream_allocation_table`, `enable_dpia_link_output`, `disable_dpia_link_output`, `set_dio_dpia_link_test_pattern`, and singleton `dpia_link_hwss`.
- Dependencies: combines DIO helpers with DPIA-specific encoder callbacks like `enable_dpia_output`/`disable_dpia_output`, DMUB API `dc_process_dmub_set_mst_slots`, and link-service FEC policy.
- Integration role: used for flexible DIG mapping / USB4 tunneled endpoints; it keeps most DIO behavior but swaps PHY control and payload accounting.
- Risks: lane-settings callback is a stub, so any caller expecting per-lane programming gets no-op behavior. Pre-training behavior changes based on `enable_dpia_pre_training` and `unify_link_enc_assignment`, which makes sequencing conditional.
- Study notes: unlike normal DIO, test-pattern programming only allows `DP_TEST_PATTERN_VIDEO_MODE`; non-video patterns are ignored here.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_dpia.h`
- Purpose: declarations for DPIA HWSS access plus small mode constants.
- Important symbols: `DIG_SST_MODE`, `DIG_MST_MODE`, `get_dpia_link_hwss`, `can_use_dpia_link_hwss`.
- Dependencies: includes `link_hwss.h`.
- Integration role: lets the rest of link code treat DPIA as another `link_hwss` backend while preserving DPIA-specific dig mode values.
- Risks: the `DIG_MST_MODE` literal `5` is non-obvious and hardware-specific.
- Study notes: this header is intentionally thin because implementation largely reuses DIO entry points.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.c`
- Purpose: HWSS implementation for HPO DP / 128b-132b style link hardware using HPO stream and link encoders instead of classic DIG/DIO blocks.
- Important symbols: `set_hpo_dp_throttled_vcp_size`, `set_hpo_dp_hblank_min_symbol_width`, HPO stream/link encoder setup helpers, and singleton `hpo_dp_link_hwss`.
- Dependencies: uses `hpo_dp_stream_encoder`, `hpo_dp_link_encoder`, DCCG clock-gating hooks, and link-service bandwidth helpers.
- Integration role: provides the alternative backend for DP2/HPO-capable paths, especially around payload throttling and HPO-specific PHY/test-pattern programming.
- Risks: fewer null checks than DIO code; many vtable calls are assumed mandatory. `set_hblank_min_symbol_width` depends on fixed-point math and current timing/link-bandwidth state.
- Study notes: compare this file to DIO HWSS to see the architectural split: HPO moves throttling and test-pattern control onto HPO-specific encoder objects.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_dp.h`
- Purpose: header for the HPO DP HWSS implementation.
- Important symbols: declarations for HPO stream setup, DP output, allocation updates, audio, capability check, and `get_hpo_dp_link_hwss`.
- Dependencies: includes `link_hwss.h` and `link_service.h`.
- Integration role: exposes the HPO-specific backend to selector code and to retimer specializations.
- Risks: `set_hpo_dp_hblank_min_symbol_width` is declared twice; harmless to C compilation but a maintenance smell.
- Study notes: unlike DIO headers, this interface includes HPO-only throttling and hblank-symbol programming helpers.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.c`
- Purpose: HPO DP specialization for fixed-VS/PE retimer links, adding retimer FFE programming and square-pattern override logic on top of HPO DP HWSS.
- Important symbols: `dp_hpo_fixed_vs_pe_retimer_set_tx_ffe`, `dp_hpo_fixed_vs_pe_retimer_program_override_test_pattern`, `set_hpo_fixed_vs_pe_retimer_dp_link_test_pattern`, and singleton `hpo_fixed_vs_pe_retimer_dp_link_hwss`.
- Dependencies: builds on HPO DP and DIO retimer helpers; uses `configure_fixed_vs_pe_retimer`, HPO link encoder FFE control, and current/pending DP test-pattern state.
- Integration role: selected through `requires_fixed_vs_pe_retimer_hpo_link_hwss()` for DP2/HPO links that also require the retimer workaround path.
- Risks: heavy reliance on magic vendor tables and pattern-state transitions. `msleep(50)` after most test-pattern changes is a timing dependency that can hide sequencing issues.
- Study notes: this file is the HPO analog of the DIO retimer specialization, but it also remaps square-wave test patterns to `PRBS31` on hardware plus retimer-side override programming.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_hpo_fixed_vs_pe_retimer_dp.h`
- Purpose: declarations for the HPO fixed-VS/PE retimer specialization.
- Important symbols: `requires_fixed_vs_pe_retimer_hpo_link_hwss` and `get_hpo_fixed_vs_pe_retimer_dp_link_hwss`.
- Dependencies: includes `link_service.h`.
- Integration role: narrow selector/access header for the specialized HPO backend.
- Risks: very small interface means most behavior is implicit in the `.c` file’s reuse of HPO/DIO helpers.
- Study notes: this is a pure specialization header, not a general HPO API.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.c`
- Purpose: no-op HWSS backend for virtual links.
- Important symbols: `virtual_setup_stream_encoder`, `virtual_setup_stream_attribute`, `virtual_reset_stream_encoder`, and `virtual_link_hwss`.
- Dependencies: only depends on `link_hwss_virtual.h`; all functions discard arguments.
- Integration role: provides a safe placeholder `link_hwss` where no physical link programming is required.
- Risks: because it is intentionally empty, any caller expecting side effects must not route real hardware paths here.
- Study notes: useful as a baseline for understanding which callbacks are truly mandatory in `struct link_hwss`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/hwss/link_hwss_virtual.h`
- Purpose: declarations for the virtual/no-op HWSS.
- Important symbols: virtual setup/reset functions and `get_virtual_link_hwss`.
- Dependencies: includes `core_types.h`.
- Integration role: lets other code reuse the trivial virtual callbacks directly, not just via the singleton.
- Risks: minimal; it is a thin header around stubs.
- Study notes: HPO FRL reuses these virtual callbacks for parts of its implementation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.c`
- Purpose: main link/sink detection state machine for physical, DP, eDP, dongle, MST, EDID, HDCP, and capability-verification flows.
- Important symbols: `link_detect_connection_type`, `detect_link_and_local_sink`, `detect_dp`, `discover_dp_mst_topology`, `verify_link_capability`, `link_add_remote_sink`, `link_remove_remote_sink`, and HDCP helpers.
- Dependencies: broadest file in this subset; it calls into DDC/DDC-over-AUX, DPCD, HPD, DP capability/training/DPIA helpers, DM helpers for EDID/MST/HDCP, and link encoder alt-mode checks.
- Integration role: owns transition between disconnected/connected states, populates `local_sink`, updates DPCD/EDID-derived state, and decides whether to hand off to MST topology management.
- Risks: large function surface with many protocol-specific branches and policy flags. There are many stateful side effects on `link` fields (`type`, `dpcd_caps`, `wa_flags`, `verified_link_cap`, `local_sink`) and several early returns that must preserve reference counts.
- Study notes: the core flow is `link_detect()` -> `detect_link_and_local_sink()` -> optional `verify_link_capability()` -> optional MST delegation. Read with an eye on connector type, endpoint type, and detect reason, since those three axes drive most branching.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_detection.h`
- Purpose: public detection API for the link subsystem.
- Important symbols: `link_detect`, `link_detect_connection_type`, remote-sink add/remove, MST topology reset, status/HDCP queries, and DPRX state clearing.
- Dependencies: includes `link_service.h`.
- Integration role: this is the interface wired into `link_service` by `link_factory.c`.
- Risks: callers can manipulate remote sinks and topology state, so misuse can desynchronize software from actual hardware topology.
- Study notes: this header cleanly separates detection/state-query responsibilities from DPMS and validation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.c`
- Purpose: owns stream DPMS sequencing and associated link enable/disable flows across DP, eDP, MST, HDMI/DVI, LVDS, analog, virtual, DSC, and USB4 bandwidth allocation.
- Important symbols: `link_set_dpms_on`, `link_set_dpms_off`, `enable_link_*` helpers, MST payload alloc/dealloc paths, DSC helpers (`link_set_dsc_on_stream`, `link_set_dsc_pps_packet`, `link_set_dsc_enable`), and HDMI retimer/redriver programming helpers.
- Dependencies: central orchestrator over `link_hwss`, validation helpers, DPCD/DDC/HPD/DP training/panel-replay modules, resource and clock managers, DSC/DCCG/VPG blocks, and PSP stream-config updates.
- Integration role: this is the runtime programming engine once a stream is validated and detected; it sequences physical link bring-up/tear-down and payload management.
- Risks: sequencing is delicate and highly signal-specific. The file mixes backend link control, front-end DSC programming, retimer I2C writes, and DM state updates; comments explicitly note gray-area ownership and lock-order hazards. Failure handling is asymmetric: some DP link-training failures continue, some abort.
- Study notes: useful reading order is `link_set_dpms_on/off`, then `enable_link`, then MST payload helpers, then DSC helpers. The file also exposes practical implementation details like FEC timing, AVMUTE handling, and DP2 SST payload allocation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_dpms.h`
- Purpose: public DPMS/link-programming API plus selected DSC and payload helpers.
- Important symbols: `link_set_dpms_on`, `link_set_dpms_off`, blanking helpers, MST payload resize APIs, DSC APIs, and `link_calculate_sst_avg_time_slots_per_mtp`.
- Dependencies: includes `link_service.h`.
- Integration role: used by link-service construction and by other link code that needs DPMS-side helper routines.
- Risks: exposes fairly low-level operations, especially DSC toggles and payload resizing, which require consistent pipe/link state.
- Study notes: the header reflects how much runtime link programming remains owned by the link subsystem rather than a narrower HW block layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.c`
- Purpose: constructs the `link_service` function table and creates/destroys `dc_link` objects for both physical and DPIA endpoints.
- Important symbols: `link_create_link_service`, `link_destroy_link_service`, `construct_link_service_*` groups, `construct_phy`, `construct_dpia`, `link_create`, and `link_destroy`.
- Dependencies: binds together detection, DPMS, DDC, capability, PHY, IRQ, panel-control, replay, CTS, and trace modules; also depends on BIOS tables, GPIO services, resource-pool factories, and connector/encoder metadata.
- Integration role: this file is the composition root for the link subsystem. It turns many standalone modules into one service object and initializes per-link runtime state from BIOS/hardware discovery.
- Risks: `construct_phy` is long and imperative, with many failure labels and stateful allocations. Resource tracking for encoders, HPD IRQ sources, and panel controllers must stay synchronized with creation/destruction logic.
- Study notes: read the service-construction section separately from the link-object construction section. The former explains subsystem boundaries; the latter explains how connector type, encoder type, and endpoint type shape `dc_link`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_factory.h`
- Purpose: declarations for link object creation/destruction.
- Important symbols: `link_create`, `link_destroy`.
- Dependencies: includes `link_service.h` for `link_init_data` and `dc_link`.
- Integration role: simple public entry point used by the link service factory and likely higher DC initialization code.
- Risks: none in the header itself; lifecycle complexity is in the implementation.
- Study notes: a minimal API hides a substantial amount of BIOS/resource initialization in `link_factory.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_hwss_hpo_frl.c`
- Purpose: small HWSS backend for HPO FRL stream-attribute setup.
- Important symbols: `setup_hpo_frl_stream_attribute`, `hpo_frl_link_hwss`, `can_use_hpo_frl_link_hwss`, `get_hpo_frl_link_hwss`.
- Dependencies: uses `hpo_frl_stream_encoder` and reuses virtual setup/reset callbacks from `virtual/virtual_link_hwss.h`.
- Integration role: covers an FRL-specific path where only stream attributes appear to need custom programming in this subset.
- Risks: very thin implementation; missing callbacks imply other sequencing must be handled elsewhere. Dependency path uses a different include namespace (`virtual/virtual_link_hwss.h`) than the local virtual HWSS files shown here.
- Study notes: the only substantive logic is counting ODM segments and passing FRL borrow parameters into `hdmi_frl_set_stream_attribute`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.c`
- Purpose: accessors for current link-resource mappings and HPO resource recycling state.
- Important symbols: `link_get_cur_link_res`, `link_get_cur_res_map`, `link_restore_res_map`.
- Dependencies: walks `dc->current_state->res_ctx.pipe_ctx[]` and uses DP encoding-format helpers to reason about HPO DP availability.
- Integration role: bridges global DC resource state and per-link logic, especially around limited HPO DP encoder availability.
- Risks: restoration logic mutates `verified_link_cap.link_rate` as a fallback policy when HPO resources are exhausted; that is a strong side effect for a resource helper.
- Study notes: the recycle-map logic is specifically about links that report 128b/132b capability but are not currently using it.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_resource.h`
- Purpose: declarations for link-resource accessors.
- Important symbols: `link_get_cur_res_map`, `link_restore_res_map`, `link_get_cur_link_res`.
- Dependencies: includes `link_service.h`.
- Integration role: small API surface used by link-service construction and link-selection logic.
- Risks: none in the header; semantics depend on mutable global DC state.
- Study notes: pairs naturally with `link_resource.c`; there is no policy in the header itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.c`
- Purpose: timing/bandwidth validation for links, especially DP bandwidth checks, dongle capability checks, USB4 tunnel bandwidth aggregation, and DP audio hblank-overhead calculations.
- Important symbols: `link_validate_mode_timing`, `dp_link_bandwidth_kbps`, `link_validate_dp_tunnel_bandwidth`, `dp_required_hblank_size_bytes`, and helper logic for dongles and audio layout math.
- Dependencies: uses DP capability/DPIA bandwidth helpers, timing bandwidth calculators, and many capability fields from `dpcd_caps`/dongle descriptors.
- Integration role: policy layer that decides whether a stream timing is supportable on the current link/cable/dongle/tunnel configuration.
- Risks: capability interpretation is dense and branchy, especially for active dongles and FRL/TMDS crossover. Bandwidth math mixes several encodings, units, and fixed-point assumptions; regressions here would manifest as false pass/fail validation.
- Study notes: key split is between mode validation (`link_validate_mode_timing`) and shared formula helpers (`dp_link_bandwidth_kbps`, `dp_required_hblank_size_bytes`). The audio hblank computation is explicitly duplicated from another block per comment.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/link/link_validation.h`
- Purpose: public validation/bandwidth API for the link subsystem.
- Important symbols: `link_validate_mode_timing`, `link_validate_dp_tunnel_bandwidth`, `dp_link_bandwidth_kbps`, `dp_required_hblank_size_bytes`.
- Dependencies: includes `link_service.h`.
- Integration role: exposes both policy entry points and reusable formula helpers to the wider display stack.
- Risks: callers need to supply consistent `dc_stream_state`, `dc_link`, and timing/audio parameter structs; the API does not enforce that.
- Study notes: this header marks the boundary between link capability policy and the runtime DPMS/detection code.
