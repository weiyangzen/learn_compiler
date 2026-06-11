## `sources/bpf-next/drivers/gpu/drm/amd/display/include/fixed31_32.h`
Purpose: public fixed-point math API for DAL display code using signed 31.32 format (`struct fixed31_32 { long long value; }`).

Important symbols/configuration: constants (`dc_fixpt_zero/epsilon/half/one`), inline constructors/comparators/arithmetic, declared higher-cost ops (`dc_fixpt_mul`, `dc_fixpt_exp`, `dc_fixpt_log`, trig/reciprocal), and hardware-format conversion helpers (`dc_fixpt_u4d19`, `u0d19`, `s4d19`, etc.). Overflow protection is assert-based via `ASSERT(...)`, not error-return based.

Dependencies/integration: low-level utility consumed by color math and likely timing/scaler code; assumes `bool`, `ASSERT`, and integer macros/types come from surrounding kernel/DAL headers.

Risks: `LLONG_MIN/MAX` are redundantly defined twice; negative-value semantics for `dc_fixpt_floor`, `dc_fixpt_round`, and `dc_fixpt_ceil` do not match mathematical floor/ceil for negatives; many domain limits are documented but unenforced at runtime (`log`, `pow`, trig ranges); shift/add/sub rely on assertions, so release behavior depends on build config.

Study notes: treat this as the numeric substrate for color/gamma code. Declared-but-not-defined functions here are the real implementation boundary to inspect next if numeric behavior matters.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_interface.h`
Purpose: opaque GPIO handle API for open/read/write/mode/config/lock operations.

Important symbols/configuration: `struct gpio` is opaque; lifecycle is `dal_gpio_open*`/`dal_gpio_close`; accessors expose mode, ID, enum value, pin info, sync source, output polarity, and typed downcasts (`dal_gpio_get_ddc/hpd/generic`).

Dependencies/integration: depends on `gpio_types.h` enums/config structs and `grph_object_defs.h` for `sync_source`. This is the per-pin interface used by higher-level GPIO/DDC/HPD services.

Risks: interface is stateful but contract details are external; `open` vs `open_ex` difference is not documented here; error reporting is coarse (`enum gpio_result`).

Study notes: use this header with `gpio_service_interface.h`; this file is the consumer-facing per-object API, not the factory/service layer.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_service_interface.h`
Purpose: factory/service API for creating and destroying GPIO-related objects and DDC/IRQ helpers.

Important symbols/configuration: `dal_gpio_service_create`, `dal_gpio_create`, `dal_gpio_create_irq`, `dal_gpio_service_create_irq`, generic mux creation/configuration, DDC creation/open/change/close, and IRQ-source accessors (`dal_irq_get_source`, `dal_irq_get_rx_source`, `dal_irq_get_read_request`).

Dependencies/integration: pulls in `gpio_types.h`, `gpio_interface.h`, and `hw/gpio.h`. It binds abstract GPIO objects to ASIC generation/environment (`enum dce_version`, `enum dce_environment`, `struct dc_context`).

Risks: many objects are opaque and type-coupled; ownership rules are split across multiple destroy functions (`dal_gpio_destroy`, `dal_gpio_destroy_irq`, `dal_gpio_destroy_ddc`, etc.), so misuse can leak or double-destroy.

Study notes: this is the composition layer between display core and concrete GPIO/DDC/HPD/IRQ implementations.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/gpio_types.h`
Purpose: shared GPIO enums and configuration structures.

Important symbols/configuration: result codes, GPIO categories (`gpio_id`), pin descriptors (`gpio_pin_info`), mode enum (`gpio_mode`), DDC/HPD/generic/GSL enums, config union (`struct gpio_config_data`), and specialized config payloads for DDC, HPD, generic mux, and GSL mux.

Dependencies/integration: base type vocabulary for both `gpio_interface.h` and `gpio_service_interface.h`; avoids heavier inter-component includes by storing some identifiers as plain integers (`gsl_group` comment).

Risks: some enum bounds look asymmetric or intentionally narrow (`GPIO_GENERIC_MAX = GPIO_GENERIC_B` despite A..G existing), so callers should not assume MIN/MAX cover all listed enum constants. Bitmask constants (`BUNDLE_A_MASK`, `BUNDLE_B_MASK`) are unexplained here.

Study notes: this file defines the control plane for GPIO objects; actual behavior depends on implementation elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_ctrl_defs.h`
Purpose: large shared schema header for BIOS/parser/ASIC-control/display-object metadata.

Important symbols/configuration: device abstractions (`dal_device_type`, `device_id`), I2C/HPD descriptors, timing structs (`device_timing`, `embedded_panel_info`), firmware/VRAM/spread-spectrum info, transmitter/channel-mapping structs, integrated BIOS info blob (`struct integrated_info`), and assorted constants for array sizes and sentinel values.

Dependencies/integration: includes `grph_object_defs.h`; many structs are clearly ABI-shaped copies of ATOM BIOS data and are likely filled by BIOS parsing code then consumed across DAL.

Risks: heavy use of bitfields and packed-like BIOS-facing layouts makes compiler/endianness assumptions important; comments indicate versioned structure growth (`V6`, `V7`, `V9`, `V11`, `V2.1`) without explicit tagging in the C type itself.

Study notes: treat this as a schema/contract header rather than logic. The nested `integrated_info` is especially important for firmware-derived platform capabilities.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_defs.h`
Purpose: shared enums/constants for graphics objects, connectors, transmitters, sync sources, and board layout metadata.

Important symbols/configuration: `enum hpd_source_id`, `enum channel_id`, `enum transmitter`, `enum sync_source`, connector physical size/layout types, and board slot/connectors layout structs.

Dependencies/integration: includes `grph_object_id.h`; provides common identifiers used across display topology, GPIO sync routing, and BIOS parsing.

Risks: `DECODE_CHANNEL_ID` is macro-based stringification with repeated evaluation risk if passed expressions; sync-source enum mixes controllers, GSL groups, GSL IOs, regular IOs, and special cases into one space.

Study notes: useful as the “wiring vocabulary” between BIOS object discovery and runtime routing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/grph_object_id.h`
Purpose: compact 32-bit graphics object identifier encoding and typed extraction helpers.

Important symbols/configuration: object-type enums, per-type ID enums (controller, clock source, encoder, connector, engine, etc.), `struct graphics_object_id` bitfield layout, init/to-uint helpers, typed getters, equality helper, and `dc_connector_supports_analog`.

Dependencies/integration: foundational ID type for other display headers. Uses bitfields to mirror BIOS/object encodings while keeping the struct self-contained.

Risks: `dal_graphics_object_id_to_uint` depends on current bit layout assumptions; bitfield packing is compiler-sensitive in principle, though helper comments say layout must stay stable.

Study notes: this is a central ABI-ish identifier wrapper. Many higher layers pass `graphics_object_id` instead of raw enums.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/hdcp_msg_types.h`
Purpose: typed representation of HDCP protocol message IDs, versions, link selection, and per-message buffers.

Important symbols/configuration: `enum hdcp_message_id` covers HDCP 1.4, HDCP 2.2, and PS175 chip commands; `struct hdcp_protection_message` carries version, DVI-link selector, message ID, length, retry budget, payload pointer, and status.

Dependencies/integration: likely used by HDCP DDC/PSP code to standardize message dispatch and logging.

Risks: payload ownership/lifetime is external (`uint8_t *data`); enum includes protocol-specific IDs from multiple transports in one namespace.

Study notes: this is a protocol message catalog, not the state machine itself.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/irq_service_interface.h`
Purpose: minimal IRQ service interface for enabling, acknowledging, and decoding DC interrupt sources.

Important symbols/configuration: `struct irq_service_init_data`, `dal_irq_service_set`, `dal_irq_service_ack`, and `dal_irq_service_to_irq_source`.

Dependencies/integration: depends on external `dc_context` and `enum dc_irq_source`; likely wrapped by display manager or GPIO IRQ helpers.

Risks: no creation function is shown here, only destroy and operations, so actual instantiation is elsewhere; bool return type collapses detailed failure causes.

Study notes: this is a narrow service boundary around hardware interrupt source mapping.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/link_service_types.h`
Purpose: DisplayPort/eDP link-training and MST support types.

Important symbols/configuration: DP power and eDP revision enums; bandwidth-efficiency constants; `struct link_training_settings` with requested link settings, per-lane voltage/pre-emphasis/post-cursor arrays, training pattern selections, wait/loop limits, LTTPR mode flags, and mutable training-state arrays (`hw_lane_settings`, `dpcd_lane_settings`); DP test-pattern enums/macros; `union dpcd_training_lane_set`; MST allocation table structs.

Dependencies/integration: includes `grph_object_id.h`, `dal_types.h`, `irq_types.h`; depends on many external DP/DC types (`dc_link_settings`, `dc_lane_settings`, `dpcd_training_lane`, etc.). Used by link-training code and MST bandwidth programming.

Risks: header explicitly mixes immutable “settings” with mutable training state and marks that as technical debt; bitfield union depends on endian macros; test-pattern enum is broad and transport-specific.

Study notes: this is the contract surface for DP training policy and MST payload representation.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/logger_interface.h`
Purpose: logger-facing helper declarations and convenience macros for DAL/DC logging.

Important symbols/configuration: trace helpers (`update_surface_trace`, `post_surface_trace`, `context_clock_trace`), one-shot not-implemented macro `DAL_LOGGER_NOT_IMPL`, connector/event/performance macros, and display stats wrappers.

Dependencies/integration: includes `logger_types.h`; depends on `DRM_WARN`, `dm_get_timestamp`, `dc->debug.performance_trace`, and external logging functions (`dm_dtn_log_*`).

Risks: many macros rely on ambient identifiers (`dc_ctx`, `dc`, `log_ctx`, `DC_LOGGER`) existing in scope; this is convenient but brittle.

Study notes: use this together with `logger_types.h`; most logic is macro indirection into DRM logging categories.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/logger_types.h`
Purpose: logging category macros and tiny logger-related structs.

Important symbols/configuration: `DC_LOG_*` macros map categories to `drm_*`/`pr_debug` calls; `struct dc_log_buffer_ctx` is a simple append buffer; `struct dal_logger` currently only stores `struct drm_device *dev`.

Dependencies/integration: includes `os_types.h`; almost all higher-level logger macros in `logger_interface.h` collapse to these definitions.

Risks: category macros hardcode transport-specific logging paths (`drm_dbg_dp`, `drm_dbg_kms`, `pr_debug`) and rely on a `DC_LOGGER` macro/context being defined elsewhere.

Study notes: important mostly for understanding logging side effects and category routing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/set_mode_types.h`
Purpose: HDMI infoframe raw/bitfield layout types used during mode programming.

Important symbols/configuration: `enum info_frame_flag`, `struct hdmi_info_frame_header`, packed `struct info_packet_raw_data`, and `union hdmi_info_packet` exposing both raw bytes and AVI-infoframe bitfields.

Dependencies/integration: includes `dc_types.h` and `<linux/hdmi.h>`; likely used by mode-set/output-packet programming code.

Risks: heavy bitfield use plus `#pragma pack(1)` makes layout assumptions compiler-sensitive; field names mirror spec bit positions rather than semantic names, so usage is easy to misuse without the HDMI spec.

Study notes: this is a transport packet schema, not a packet builder.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/signal_types.h`
Purpose: signal-type enum plus classification helpers for HDMI/DP/DVI/LVDS/RGB/virtual outputs.

Important symbols/configuration: `enum signal_type` bit flags, `signal_type_to_string`, and inline predicates like `dc_is_dp_signal`, `dc_is_tmds_signal`, `dc_is_audio_capable_signal`, `dc_is_rgb_signal`.

Dependencies/integration: used broadly across display routing, HDCP mode selection, FreeSync packet logic, and output programming.

Risks: enum values are bit flags, but helpers mostly compare exact enum values rather than treat them as bitmasks; callers should not OR signal types unless downstream code explicitly supports it.

Study notes: this is the canonical signal taxonomy for the subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/include/vector.h`
Purpose: generic dynamically sized vector container with optional type-safe wrapper macros.

Important symbols/configuration: `struct vector` tracks byte container, element size, count/capacity, and `dc_context`; APIs cover construct/create/presized-create, insert/append, index access/set, clone, remove, reserve, clear; macros generate typed wrappers.

Dependencies/integration: relies on external allocation/error handling in implementation not shown here. Intended as shared utility across DAL.

Risks: raw `void *`/byte container API means no compile-time ownership or lifetime safety; comments say `dal_vector_insert_at` is private-ish but it is declared publicly.

Study notes: the macros pass values directly to generic functions, so the underlying implementation must expect pointers or values exactly as callers provide.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/Makefile`
Purpose: build manifest for DAL color module.

Important symbols/configuration: `MOD_COLOR = color_gamma.o color_table.o`, then prefixes with `$(AMDDALPATH)/modules/color/` and appends to `AMD_DISPLAY_FILES`.

Dependencies/integration: ties the color module into the broader AMD display build; no conditional compilation in this snippet.

Risks: none in logic; simple source list.

Study notes: only `color_gamma.c` and `color_table.c` are built from this directory in the provided subset.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.c`
Purpose: core LUT/distributed-point generation for regamma, degamma, PQ, HLG, and FreeSync HDR tone-mapping curves.

Important symbols/configuration: global `coordinates_x[MAX_HW_POINTS + 2]`; hardcoded PQ lookup numerators for 80-nit SDR white; X-point setup (`setup_x_points_distribution`); PQ/HLG compute helpers; precompute caches (`precompute_pq`, `precompute_de_pq`); coefficient builder for sRGB/709/gamma 2.2/2.4/2.6; distributed-point builders (`build_regamma`, `build_degamma`, `build_pq`, `build_de_pq`, `build_hlg_*`, `build_freesync_hdr`); user-ramp mapping/interpolation (`find_software_points`, `calculate_interpolated_hardware_curve`, `apply_lut_1d`); public entry points `mod_color_calculate_regamma_params` and `mod_color_calculate_degamma_params`.

Dependencies/integration: depends on `dc.h`, `opp.h`, `color_gamma.h`, `color_table.h`, and fixed-point math APIs. It fills `dc_transfer_func_distributed_points` for hardware programming and optionally composes user ramps or 1D LUTs.

Risks: global mutable caches/tables and init flags are unsynchronized; many numeric branches rely on hardcoded assumptions (`sdr_white_level == 80`, fixed X-point distribution, skipped low-PQ regions, end-exponent conventions); several paths clamp silently; functions assume external structs/macros (`kvzalloc_obj`, `BREAK_TO_DEBUGGER`, `ARRAY_SIZE`) behave correctly. `apply_lut_1d` assumes 4096-entry LUT semantics. The math is dense and sensitive to fixed-point precision/domain issues.

Study notes: this is the main color-curve engine in the subset. Read alongside `fixed31_32.h` and `color_table.c`. The public flow is: generate base curve by transfer function, optionally map through user ramp/custom LUT, then emit distributed points for hardware.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_gamma.h`
Purpose: declarations and small data-model header for color gamma/tone-mapping code.

Important symbols/configuration: regamma ADL compatibility structs (`regamma_flags`, `regamma_ramp`, `regamma_coeff`, `regamma_lut`), HDR tone-mapping params (`struct hdr_tm_params`), calculation cache (`struct calculate_buffer`), and `translate_from_linear_space_args`; declares setup/precompute and public calculate functions.

Dependencies/integration: includes `color_table.h`; exports interfaces consumed by display/color programming code.

Risks: parameter naming in prototypes (`mapUserRamp`, `canRomBeUsed`) differs stylistically from C file but not semantically; comments mention Windows escape/API compatibility, so some layout expectations are ABI-relevant.

Study notes: the `calculate_buffer` exists to amortize expensive `pow` work across LUT regions.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.c`
Purpose: storage and init-state tracking for precomputed PQ and de-PQ tables.

Important symbols/configuration: static `pq_table`, `de_pq_table`, and booleans `pq_initialized`, `de_pg_initialized`; trivial getters/setters around `enum table_type`.

Dependencies/integration: used by `color_gamma.c` for lazy precomputation caching.

Risks: no locking around global mutable state; `de_pg_initialized` name looks like a typo for `de_pq_initialized` but is internally consistent.

Study notes: this file is intentionally tiny; the actual table population lives in `color_gamma.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/color_table.h`
Purpose: shared constants and API for cached color tables.

Important symbols/configuration: LUT geometry constants (`NUM_PTS_IN_REGION`, `NUM_REGIONS`, `MAX_HW_POINTS`), `enum table_type`, and getters/setter prototypes.

Dependencies/integration: included by `color_gamma.h`/`.c`; `MAX_HW_POINTS` defines the hardware LUT/distributed-point granularity used throughout the color module.

Risks: only two table types are supported; callers must coordinate init-state themselves.

Study notes: this header is the size/config anchor for the module’s distributed-point math.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/color/luts_1d.h`
Purpose: structs for 1D LUT point generation/output formatting.

Important symbols/configuration: `struct point_config`, `struct lut_point`, and `struct pwl_1dlut_parameter` containing 34 curve points, 2 point configs, 256 resulting LUT points, and `hw_points_num`.

Dependencies/integration: includes `hw_shared.h`; likely used by hardware-specific LUT programming code outside the shown subset.

Risks: fixed array sizes imply ABI/programming-model assumptions; implementation is not shown here.

Study notes: this is schema-only in the provided material.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/freesync/Makefile`
Purpose: build manifest for the FreeSync module.

Important symbols/configuration: only `freesync.o` is built and appended into `AMD_DISPLAY_FILES`.

Dependencies/integration: standard DAL Makefile pattern.

Risks: none in logic.

Study notes: all visible FreeSync logic for this subset is centralized in `freesync.c`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/freesync/freesync.c`
Purpose: FreeSync/VRR policy engine for refresh-range calculation, BTR/LFC handling, fixed-refresh/static-ramp behavior, flip-interval workaround, and VSIF/SDP packet generation.

Important symbols/configuration: `struct core_freesync` wrapper; refresh/duration conversion helpers; `mod_freesync_calc_v_total_from_refresh`; BTR and fixed-refresh policy (`apply_below_the_range`, `apply_fixed_refresh`, `update_v_total_for_static_ramp`); flip workaround detection; VSIF builders for v1/v2/v3 and DP SDP 1.3 repacking; public APIs `mod_freesync_create/destroy`, `mod_freesync_build_vrr_params`, `mod_freesync_handle_preflip`, `mod_freesync_handle_v_update`, `mod_freesync_build_vrr_infopacket`, `mod_freesync_calc_nominal_field_rate`, `mod_freesync_get_freesync_enabled`.

Dependencies/integration: depends on `dc_stream_state`, `mod_vrr_params`, `mod_freesync_config`, `dc_info_packet`, `signal_types` helpers, and DM timestamp services. It sits between stream timing/caps and hardware programming of VRR limits/infoframes.

Risks: lots of heuristic thresholds/hysteresis constants; arithmetic is integer-heavy and transport-specific (HDMI ceiling behavior differs intentionally); state mutations across preflip/vupdate depend on call ordering; infoframe packing is version-sensitive and hand-built. Some branches silently cap invalid panel ranges.

Study notes: this is policy, not low-level register code. The most important conceptual split is between range derivation (`build_vrr_params`), per-frame adaptation (`handle_preflip`/`handle_v_update`), and signaling (`build_vrr_infopacket`).

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/Makefile`
Purpose: build manifest for the HDCP module.

Important symbols/configuration: builds `hdcp_ddc.o`, `hdcp_log.o`, `hdcp_psp.o`, `hdcp.o`, `hdcp1_execution.o`, `hdcp1_transition.o`, `hdcp2_execution.o`, `hdcp2_transition.o`.

Dependencies/integration: adds the HDCP state machine, DDC IO, logging, and PSP-backed crypto/session pieces into AMD display build.

Risks: none in logic.

Study notes: only a subset of those implementation files is visible here, so some protocol actions are declared but not inspectable.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.c`
Purpose: top-level HDCP connection/display manager and state-machine dispatcher.

Important symbols/configuration: error/retry tracking (`push_error_status`), CP-desired checks for HDCP1/2, execution/transition dispatchers, auth/connection reset helpers, display update handling, public APIs (`mod_hdcp_setup`, `teardown`, `add_display`, `remove_display`, `update_display`, `query_display`, `reset_connection`, `process_event`), and `mod_hdcp_signal_type_to_operation_mode`.

Dependencies/integration: depends on `hdcp.h` plus unseen transition/execution/DDC/PSP/log modules. It orchestrates per-link state, per-display topology, timers/callback outputs, and retry-based disabling of HDCP versions.

Risks: correctness depends heavily on external state helpers and transition modules; resets clear broad state aggressively; retry counters can permanently disable HDCP1/2 for a connection after repeated failures; `memcmp`-based “no change” tests assume plain-struct comparability.

Study notes: this file is the control shell around the actual HDCP protocol state machines.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp.h`
Purpose: internal HDCP module header defining state IDs, transition-input/message structs, state/context containers, helper inlines, and cross-file prototypes.

Important symbols/configuration: `mod_hdcp_transition_input_hdcp1/2`, `mod_hdcp_message_hdcp1/2`, `mod_hdcp_connection`, `mod_hdcp_authentication`, `mod_hdcp_state`, top-level `struct mod_hdcp`, all HDCP1/2 and DP state enums, helpers for mode/state classification, callback/watchdog output helpers, display-topology helpers, and prototypes for execution/transition/DDC/PSP/log functions.

Dependencies/integration: includes public `mod_hdcp.h`, logging support, and DRM DP/HDCP helper headers. This is the internal contract tying all HDCP source files together.

Risks: large internal state blob with many plain `uint8_t` result flags; state IDs are numeric ranges relied on by helper predicates; some helper behavior is subtle, e.g. `set_state_id` also stops previous timers.

Study notes: use this as the state-machine map. The ranges define whether a current state is HDCP1, HDCP1-DP, HDCP2, or HDCP2-DP.

## `sources/bpf-next/drivers/gpu/drm/amd/display/modules/hdcp/hdcp1_execution.c`
Purpose: HDCP 1.x execution-side logic for individual states on HDMI/DVI and DP.

Important symbols/configuration: local validators/checkers (`validate_bksv`, `check_ksv_ready`, DP capability/R0'/link-integrity/reauth/device-count helpers), per-state execution functions (`wait_for_active_rx`, `exchange_ksvs`, `computations_validate_rx_test_for_repeater`, `authenticated`, `wait_for_ready`, `read_ksv_list`, DP-specific `determine_rx_hdcp_capable_dp`, `wait_for_r0_prime_dp`, `authenticated_dp`), shared action wrapper `mod_hdcp_execute_and_set`, and public dispatchers `mod_hdcp_hdcp1_execution` / `_dp_execution`.

Dependencies/integration: operates on `struct mod_hdcp`, uses DDC/PSP helpers declared in `hdcp.h`, and feeds transition inputs for later state transitions.

Risks: `validate_bksv` casts a copied 5-byte BKSV buffer through `uint64_t *`, which is layout/alignment-sensitive though padded locally; many checks encode protocol policy directly from DP/HDCP helper macros; behavior is event-type sensitive and marks unexpected events rather than recovering.

Study notes: this file only executes actions and records PASS/FAIL inputs. State advancement is deferred to the separate transition files not shown here.
