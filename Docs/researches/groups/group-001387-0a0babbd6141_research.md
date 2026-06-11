## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_surface.c`
Purpose: lifecycle and utility code for `dc_plane_state` plus small refcounted alloc/free helpers for color objects (`dc_gamma`, `dc_transfer_func`, `dc_3dlut`).

Important symbols/configuration:
- `dc_plane_construct()` initializes default plane color pipeline state: identity gamma, bypass transfer/shaper/blend functions, cleared 3D LUT state, premultiplied alpha enabled.
- `dc_create_plane_state()` allocates with `kvzalloc_obj(..., GFP_ATOMIC)` and initializes `kref`.
- `dc_plane_get_status()` is the main runtime query path. It validates `plane_state->ctx->dc`, clears pending status or histogram state based on `dc_plane_status_update_flags`, forces `dc_exit_ips_for_hw_access(dc)`, then asks HW (`dc->hwss.update_pending_status`, `dpp->funcs->dpp_cm_hist_read`) to refresh software-visible plane status.
- `dc_plane_get_pipe_mask()` walks `dc_state->res_ctx.pipe_ctx[]` and ORs `hubp->inst` bits for all pipes using the target plane.
- `dc_plane_force_dcc_and_tiling_disable()` iterates all current pipes and calls `hwss.clear_surface_dcc_and_tiling` when available.
- `dc_plane_copy_config()` memcpy-copies the whole `dc_plane_state` but preserves destination `refcount`.

Dependencies:
- Public interface/types from `dc.h`; private core objects from `core_types.h`, `transform.h`, `dpp.h`, `dc_plane_priv.h`.
- Linux memory/refcount helpers: `kvzalloc_obj`, `kvfree`, `kref_*`.
- Hardware access goes through `dc->hwss` and `dpp->funcs`.

Integration role:
- This is the thin ownership/default-state layer sitting between DRM/DM plane management and the core `pipe_ctx`/HWSS pipeline.
- It relies on `dc.h`’s object layouts matching the raw-copy assumptions in `dc_plane_copy_config()`.

Risks:
- `dc_plane_copy_config()` shallow-copies embedded state wholesale; any future pointer-owning members in `dc_plane_state` would become dangerous unless explicitly preserved or refcounted.
- `dc_plane_force_dcc_and_tiling_disable()` calls the HW hook for every pipe, not just matching planes; correctness depends on the hook filtering by `plane_state`.
- `dc_plane_get_status()` has implicit power-state behavior via `dc_exit_ips_for_hw_access()`, so “read status” is not a passive operation.

Study notes:
- The file assumes `dc_plane_state` mostly owns value-type fields, not heap pointers.
- The plane status flow is “clear cached bits first, then read HW back into the same object”.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/core/dc_vm_helper.c`
Purpose: helper routines for GPU/display virtual-memory context tracking and HUBP VMID usage bookkeeping.

Important symbols/configuration:
- `vm_helper_mark_vmid_used()` shifts per-HUBP usage history (`vmid_usage[0] <- [1]`, `[1] <- 1 << pos`).
- `dc_setup_system_context()` calls `dc->hwss.init_sys_ctx()`, caches `dc_phy_addr_space_config` into `dc->vm_pa_config`, sets `valid`, enables `dc->dml2_options.gpuvm_enable`, and invokes `dc_z10_save_init(dc)`.
- `dc_setup_vm_context()` delegates per-VMID setup to `dc->hwss.init_vm_ctx`.
- `dc_get_vmid_use_vector()` ORs both history slots across all `MAX_HUBP`.
- `vm_helper_init()` sets `num_vmid` and zeroes `hubp_vmid_usage`.

Dependencies:
- `vm_helper.h` for `struct vm_helper`.
- `dc.h` for `struct dc`, address-space configs, `MAX_HUBP`, DML2 options, and HWSS hooks.

Integration role:
- Bridges address-space configuration from higher-level DC state into low-level HUBBUB/HUBP programming.
- Maintains lightweight VMID use history likely consumed by scheduling/reuse logic elsewhere.

Risks:
- `vm_helper_mark_vmid_used()` mutates a local copy of `struct vmid_usage` and never writes it back to `vm_helper->hubp_vmid_usage[hubp_idx]`; as shown, the function appears ineffective.
- `1 << pos` assumes `pos` fits the VMID bitmap width.
- `dc_setup_vm_context()` does not null-check `init_vm_ctx`; unlike `init_sys_ctx`, it assumes the hook exists.

Study notes:
- This file is tiny but central to GPUVM enablement flags: `vm_pa_config.valid` and `dml2_options.gpuvm_enable` are side effects worth tracing.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc.h`
Purpose: the main public Display Core interface and type hub. It defines capabilities, runtime state objects, update descriptors, link/sink interfaces, power/debug knobs, and most external entry points used by the rest of AMD DC.

Important symbols/configuration:
- Global limits/versioning: `DC_VER`, `MAX_SURFACES`, `MAX_PLANES`, `MAX_STREAMS`, `NUM_FAST_FLIPS_TO_STEADY_STATE`.
- Core capability/state structs:
  - `struct dc_caps`: ASIC/display feature limits, plane/color capabilities, DMUB/clock/SubVP settings.
  - `struct dc_config`: driver-supplied policy/config flags at DC creation.
  - `struct dc_debug_options`: extensive runtime/debug/wa overrides controlling clocks, power states, DML/FAMS/SubVP/DP behavior.
  - `struct dc`: top-level object holding caps/config/debug, `current_state`, `res_pool`, `hwss`, clocks, links, VM config, scratch state, DML/DML2 options.
- Plane/color pipeline:
  - `struct dc_plane_state`: full plane programming state, including addressing, geometry, tiling/DCC, color transforms, MCM/3DLUT/shaper state, update flags, status, and `kref`.
  - `struct dc_transfer_func`, `struct dc_3dlut`, `struct dc_plane_cm`, `struct dc_plane_status`.
  - `union surface_update_flags` classifies plane mutations into fast/medium/full categories.
- VM and QoS:
  - `struct dc_phy_addr_space_config`, `struct dc_virtual_addr_space_config`, `struct dc_qos_info`.
- Link/sink abstractions:
  - `struct dc_link` is very large: connection topology, training state, DPCD caps, PSR/Replay state, bandwidth allocation, HPD/AUX/DDC integration, encoder mapping.
  - `struct dc_sink` carries EDID-derived state plus link backpointer and `kref`.
- Debug/ABI-like capture:
  - `struct dc_register_software_state` records the software values that drive hardware register programming across HUBP/HUBBUB/DPP/DCCG/DSC/MPC/OPP/OPTC. This is effectively a debug schema.

Dependencies:
- Pulls in nearly every public DC subsystem header: `dc_types.h`, `dc_state.h`, `dc_plane.h`, link/gpio/logger/hdcp types, hardware block headers, DML/DML2, DMUB command definitions, SPL types.
- Many APIs depend on opaque/private structs declared here (`pipe_ctx`, `resource_pool`, `link_service`, etc.) but implemented elsewhere.

Integration role:
- This header is the contract between DC core, DM, hardware sequencing, link management, color management, VM setup, DMUB services, and debugging/benchmark tooling.
- `dc_surface.c`, `dc_vm_helper.c`, and `dc_dmub_srv.c` all rely directly on object layouts and flags defined here.

Risks:
- The interface is extremely wide; many structs mix policy, cached state, and hardware-facing fields, making ABI/layout changes risky even inside-kernel.
- Several embedded value objects also contain `kref`s (`dc_transfer_func`, `dc_3dlut`, `dc_plane_cm`), so raw copies of enclosing structs can be subtle.
- Huge debug/config surfaces (`dc_debug_options`, `dc_config`) increase combinatorial behavior and make feature interactions hard to reason about.
- `dc_register_software_state` is effectively a mirrored register-programming model; drift between comments/schema and actual programming code is a maintenance hazard.

Study notes:
- For this subset, the most relevant anchors are `struct dc`, `struct dc_plane_state`, VM config structs, and the DMUB-facing flags in `dc_caps`/`dc_debug_options`.
- The plane update taxonomy (`UPDATE_TYPE_FAST/MED/FULL` + `surface_update_flags`) explains why some DMUB fast-flip paths exist.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_bios_types.h`
Purpose: interface layer for VBIOS access, allowing DC either to use its internal BIOS parser or a caller-supplied implementation.

Important symbols/configuration:
- `struct dc_vbios_funcs`: large vtable for BIOS queries and commands.
  - Query side: connector enumeration, source-object routing, I2C/HPD info, panel info, GPIO pins, encoder caps, board layout, SoC bounding-box info, connector speed/LTTPR caps.
  - Command side: CRTC source selection, encoder/transmitter control, clock programming, spread spectrum, timing programming, display engine PLL, power gating, panel control.
- `struct dc_bios`: concrete BIOS object carrying the function table, BIOS image pointers/sizes, context, MMIO scratch register map, integrated info, firmware/VRAM/golden-table caches.

Dependencies:
- `include/bios_parser_types.h` supplies `dc_bios`, `graphics_object_id`, `bp_*` types, `integrated_info`, and result enums.

Integration role:
- Serves as the BIOS abstraction boundary for link/clock/panel bring-up and board-specific capability discovery.
- `dc_init_data` in `dc.h` exposes `vbios_override`, so the rest of DC is designed to consume this interface generically.

Risks:
- The interface mixes immutable discovery and mutable hardware commands in one vtable; callers need correct lifetime and power-state assumptions.
- `bios_local_image`, cached `fw_info`, `vram_info`, `bb_info`, and `golden_table` imply internal cache coherency obligations not enforced by the type system.

Study notes:
- This is an internal ABI surface: the exact shape of `dc_vbios_funcs` matters if alternate BIOS implementations are plugged in.
- The command set shows which low-level operations DC still expects BIOS assistance for.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_ddc_types.h`
Purpose: shared type definitions for DDC, I2C-over-AUX, and raw AUX transactions.

Important symbols/configuration:
- Transaction enums:
  - `enum aux_transaction_type`, `enum i2caux_transaction_action`, `enum aux_transaction_reply`.
  - `enum ddc_transaction_type` classifies how DDC service currently talks to the sink.
  - `enum i2c_command_engine` with default `DDC_I2C_COMMAND_ENGINE` set to software.
- Payload structs:
  - `aux_request_transaction_data` / `aux_reply_transaction_data` are low-level request/reply carriers.
  - `aux_payload` is the higher-level command used broadly in DC link code: flags for I2C-over-AUX vs DPCD, read/write, MOT, status update, defer delay, reply byte.
  - `i2c_payload` and `i2c_command` package multi-payload I2C transactions.
- Physical/service objects:
  - `struct ddc` holds GPIO pin objects and hardware DDC channel metadata.
  - `struct ddc_service` adds link/context, transaction mode, dongle type, EDID cache buffer (`2048` bytes).

Dependencies:
- Uses `struct gpio`, `struct dc_context`, `struct dc_link` from other DC headers.

Integration role:
- Type foundation for link detection, EDID reading, AUX transfers, dongle classification, and DMUB async AUX helpers declared in `dc.h`.
- `dc_link` stores a `struct ddc_service *ddc`, so this is a core transport layer.

Risks:
- `DEFAULT_AUX_MAX_DATA_SIZE` is only `16`; callers must chunk larger transfers correctly.
- `ddc_service` embeds a fixed EDID cache buffer and mutable transaction flags; concurrency assumptions are not encoded.
- The default to software I2C engine may affect timing/performance unless explicitly overridden.

Study notes:
- Distinguish the layers: raw AUX request/reply structs, generic `aux_payload`, then `ddc_service` as the persistent per-link transport/cache object.
- `display_dongle_type` is important for downstream policy decisions elsewhere.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.c`
Purpose: implementation of the DC-side DMUB/DMCUB service wrapper. It handles command submission, power/idle transitions, diagnostics, FAMS/SubVP programming, cursor updates/offload, IPS residency, and LSDMA command packaging.

Important symbols/configuration:
- Construction/lifecycle:
  - `dc_dmub_srv_create()`, `dc_dmub_srv_destroy()`, `dc_dmub_srv_construct()`.
  - Failure path centralizes through `dc_dmub_srv_handle_failure()` -> diagnostic logging + optional `dm_helpers_dmu_timeout()`.
- Command transport:
  - Two command paths based on `dmub->inbox_type`: register interface (`dc_dmub_srv_reg_cmd_list_queue_execute`) and frame-buffer/ring-buffer interface (`dc_dmub_srv_fb_cmd_list_queue_execute`).
  - `dc_dmub_srv_wait_for_idle()`, `dc_dmub_srv_cmd_run[_list]()`, `dc_wake_and_execute_dmub_cmd[_list]()`, and `dc_wake_and_execute_gpint()` wrap submission with idle-exit/re-entry handling.
- Idle/power integration:
  - `dc_dmub_srv_apply_idle_power_optimizations()`, `dc_dmub_srv_notify_idle()`, `dc_dmub_srv_exit_low_power_state()`, `dc_dmub_srv_is_hw_pwr_up()`, `dc_dmub_srv_set_power_state()`, `dc_dmub_srv_notify_fw_dc_power_state()`.
  - Behavior is heavily driven by `dc->config.disable_ips*`, `dc->debug.disable_timeout`, `dc->debug.optimize_ips_handshake`, and shared DMUB IPS state.
- FAMS/SubVP:
  - `dc_dmub_srv_p_state_delegate()` packages FAMS setup based on `stream_status->fpo_in_use`.
  - `dc_dmub_setup_subvp_dmub_command()` plus helper population functions encode SubVP/VBLANK/DRR scheduling data for firmware.
  - `dc_dmub_srv_fams2_update_config()`, `dc_dmub_srv_fams2_drr_update()`, `dc_dmub_srv_fams2_passthrough_flip()` support newer FAMS2 programming and fast-flip passthrough.
- Cursor handling:
  - `dc_send_update_cursor_info_to_dmu()` sends a two-command cursor payload when PSR/Replay or panel conditions warrant it.
  - Cursor offload: `dc_dmub_srv_cursor_offload_init()`, `dc_dmub_srv_control_cursor_offload()`, `dc_dmub_srv_program_cursor_now()`.
- Diagnostics/utilities:
  - `dc_dmub_srv_log_diagnostic_data()` dumps DMUB debug state.
  - `dc_dmub_srv_query_caps_cmd()`, `dc_dmub_srv_get_visual_confirm_color_cmd()`, `dc_dmub_srv_enable_dpia_trace()`, boot-time CRC init, pre-OS logging.
  - LSDMA wrappers package various copy/fill/register-write commands.

Dependencies:
- DC core/private internals: `dc.h`, `core_types.h`, `dc_state_priv.h`, `dc_plane_priv.h`, `resource.h`, `clk_mgr.h`.
- DMUB service layer: `../dmub/dmub_srv.h`, command unions/types from DMUB headers.
- Helper/math code: `conversion.h`, `dm_helpers.h`.
- This file relies on many opaque helpers declared elsewhere such as `resource_is_pipe_type`, `dc_state_get_stream_status`, `dc_state_get_paired_subvp_stream`, `dm_execute_dmub_cmd[_list]`.

Integration role:
- This is the operational bridge between DC software state and DMCUB firmware.
- It is not just transport; it embeds policy for power-state sequencing, scheduling metadata, timeout recovery, and feature enablement.
- Plane/stream data from `dc.h` feed directly into firmware command payloads here.

Risks:
- Idle transition logic is stateful and concurrency-sensitive (`idle_allowed`, `idle_exit_counter`, `needs_idle_wake`). Re-entrancy bugs would be hard to diagnose.
- Many waits spin or retry indefinitely when `debug.disable_timeout` is set.
- Firmware command construction assumes exact DMUB struct layouts and semantic contracts; mismatches are effectively ABI bugs.
- Some helper math is delicate: SubVP/DRR timing conversions, scale-factor reduction, watermark conversion, and line-time computations are easy places for off-by-one errors.
- `dc_dmub_srv_get_pipes_for_stream()` overwrites `pipes` with `i` instead of building a bitmask; if intended as a mask, that would be suspect from the shown code.

Study notes:
- Read this file as three layers: transport wrappers, power/idle coordination, then feature-specific payload builders.
- The most important dependency from `dc_surface.c` is `dc_plane_get_pipe_mask()`, used in FAMS2 passthrough flip packaging.
- This file contains many DCN-generation conditionals in behavioral form rather than preprocessor form; trace through `dc->caps`, `dc->config`, and `dc->debug`.

## `sources/bpf-next/drivers/gpu/drm/amd/display/dc/dc_dmub_srv.h`
Purpose: public header for the DC-side DMUB service wrapper and its auxiliary command parameter structs.

Important symbols/configuration:
- `struct dc_reg_helper_state`: tracks batched register-helper offload state (`gather_in_progress`, repeated address detection, pending `dmub_rb_cmd`, register sequence count).
- `struct dc_dmub_srv`: owns `struct dmub_srv *`, DC context pointer, register-helper state, idle tracking (`idle_exit_counter`, `idle_allowed`, `needs_idle_wake`), cached IPS driver signals, and cursor-offload enablement.
- Declares the main service APIs:
  - command execution/wrappers: `dc_dmub_srv_cmd_run[_list]`, `dc_wake_and_execute_dmub_cmd[_list]`, `dc_wake_and_execute_gpint`
  - idle/power: `dc_dmub_srv_apply_idle_power_optimizations`, `dc_dmub_srv_set_power_state`, `dc_dmub_srv_notify_fw_dc_power_state`, `dc_dmub_srv_should_detect`
  - feature hooks: SubVP/FAMS2, cursor updates/offload, IPS residency, LSDMA, boot CRC, hardware release, pre-OS info logging.
- ABI-like payload helper structs for LSDMA:
  - `lsdma_linear_sub_window_copy_params`
  - `lsdma_send_tiled_to_tiled_copy_command_params`
- `struct ips_residency_info` documents returned residency statistics layout.

Dependencies:
- `dm_services_types.h`, `dmub/dmub_srv.h`, plus forward declarations for `dc`, `pipe_ctx`, `dc_state`, `dc_surface_update`.

Integration role:
- This header is the local interface consumed by the rest of DC when it needs firmware command submission or DMUB-managed features.
- It complements `dc.h`: `dc.h` exposes a few DMUB-related high-level DC APIs, while this file exposes the service implementation surface directly.

Risks:
- The header exposes a lot of firmware-specific operational detail, which increases coupling between unrelated DC subsystems and DMUB command formats.
- Bitfield-heavy LSDMA parameter structs are layout-sensitive; callers must match firmware expectations exactly.

Study notes:
- Use this header as the map for `dc_dmub_srv.c`: most exported functions correspond to distinct firmware feature families.
- The documented comments around wake/idle wrappers are important; they define intended call discipline when DMCUB may be asleep.
