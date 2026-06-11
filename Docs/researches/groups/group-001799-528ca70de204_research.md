## `sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.c`
- Purpose: Trinity/Sumo-family Radeon DPM implementation. It parses BIOS power tables, builds software power states, programs SMU DPM tables/registers, and coordinates clock/power gating, thermal throttling, UVD/VCE clocks, NB P-states, and runtime state transitions.
- Important symbols/configuration: large hardcoded register sequences (`trinity_mgcg_shls_default`, `trinity_sysls_enable/disable`, `trinity_override_mgpg_sequences`) drive MGCG/LS/MGPG hardware setup; `trinity_power_info` flags (`enable_*`, `uvd_dpm`, `enable_bapm`) gate feature enablement; many setters write per-level SMU state table fields using `TRINITY_SIZEOF_DPM_STATE_TABLE`.
- Dependencies/integration: relies on AtomBIOS parsing/helpers (`radeon_atom_get_clock_dividers`, `atom_parse_data_header`), common R600/Sumo DPM helpers (`r600_calculate_u_and_p`, `sumo_*`), SMU messaging wrappers from `trinity_smc.c`, UVD/VCE clock helpers (`radeon_set_uvd_clocks`, `radeon_set_vce_clocks`, `vce_v1_0_enable_mgcg`), and Radeon IRQ/thermal infrastructure.
- Risks: heavy dependence on magic register sequences and BIOS tables; many routines silently return on divider-query failure; several comments/initializers mark unclear policy (`/* ??? */`, `/* XXX */`), suggesting incomplete reasoning around minimum voltage/sclk, thermal policy, and DCE interaction; `trinity_set_uvd_clock_before_set_eng_clock()` derives `current_ps` from `new_rps`, which looks suspicious and may defeat the intended old/new comparison.
- Study notes: trace lifecycle through `trinity_dpm_init()` -> `trinity_dpm_setup_asic()` -> `trinity_dpm_enable()` -> `trinity_dpm_set_power_state()`/`post_set_power_state()` -> `trinity_dpm_disable()`/`fini()`. The most important control points are state adjustment (`trinity_apply_state_adjust_rules`), per-level programming (`trinity_program_power_level`), and SMU enable/force/unforce paths.

## `sources/bpf-next/drivers/gpu/drm/radeon/trinity_dpm.h`
- Purpose: private data model and SMU-facing declarations for Trinity DPM.
- Important symbols/configuration: `struct trinity_pl` models one programmed power level; `struct trinity_ps` augments `radeon_ps` with NB P-state policy and UVD divider data; `struct trinity_sys_info` caches BIOS-derived clocks/voltages/UVD tables; `struct trinity_power_info` is the driver-private runtime state.
- Dependencies/integration: extends `sumo_dpm.h` types/macros and declares the public interface implemented in `trinity_smc.c` for SMU messages and mutex control.
- Risks: many feature toggles are plain booleans with no encapsulation; `TRINITY_POWERSTATE_FLAGS_*` reuse bit `0` across different flag namespaces, so callers must keep `nbps_flags` and `bapm_flags` separate.
- Study notes: this header is the schema for understanding `trinity_dpm.c`; follow `current_rps/current_ps` and `requested_rps/requested_ps` copying to see how generic DRM power-state objects are paired with Trinity-private payloads.

## `sources/bpf-next/drivers/gpu/drm/radeon/trinity_smc.c`
- Purpose: thin wrapper layer for sending SMU/PPSMC commands and taking/releasing the SMU mutex.
- Important symbols/configuration: `trinity_notify_message_to_smu()` writes `SMC_MESSAGE_0`, polls `SMC_RESP_0`, and interprets `0xFF`/`0xFE` as explicit failure cases; exported helpers map feature actions to message IDs (`PPSMC_MSG_*`).
- Dependencies/integration: used by `trinity_dpm.c` for BAPM enable, DPM config/force, UVD DPM config, voltage adjustment, and dynamic MGPG config; depends on register definitions from `trinityd.h` and message IDs from `ppsmc.h`.
- Risks: mutex acquisition only polls for `(SMC_INT_REQ & 0xffff) == 1` and never returns error on timeout; response handling accepts any non-error value other than 1 without complaint.
- Study notes: this file is intentionally small; most behavior is in the command side effects inside SMU firmware, not visible here.

## `sources/bpf-next/drivers/gpu/drm/radeon/trinityd.h`
- Purpose: register map and bitfield definitions for Trinity DPM/SMU/MMIO programming.
- Important symbols/configuration: defines SMU DPM state-table layout, thermal control, NB P-state config, CAC, clock/power gating, SMC mailbox registers, and generic DPM status bits. `TRINITY_SIZEOF_DPM_STATE_TABLE` in `trinity_dpm.h` depends on these offsets.
- Dependencies/integration: consumed by both `trinity_dpm.c` and `trinity_smc.c`; macros are written via `RREG32*`/`WREG32*` helpers from Radeon core.
- Risks: bitfield macros do not validate width/range; wrong field values will silently program hardware. This header is also a single source of truth for many “magic” numbers used elsewhere.
- Study notes: reading this alongside the per-level setters in `trinity_dpm.c` makes the state-table writes much easier to decode.

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v1_0.c`
- Purpose: UVD v1.0 block control for early Radeon parts: ring pointers, fence emission, firmware/memory-controller setup, start/stop, ring/IB tests.
- Important symbols/configuration: `uvd_v1_0_resume()` lays out firmware/heap/stack/session memory in UVD cache windows; `uvd_v1_0_start()` performs a staged reset/boot sequence with polling on `UVD_STATUS`; `uvd_v1_0_fence_emit()` uses `UVD_GPCOM_VCPU_*` commands; semaphores are explicitly unsupported (`false`).
- Dependencies/integration: hooks into generic Radeon ring/fence/UVD infrastructure (`radeon_uvd_resume`, `radeon_ring_test`, `radeon_uvd_get_create_msg`, `radeon_set_uvd_clocks`); uses `r600d.h` register definitions.
- Risks: heavy timeout/retry logic with device-family-specific workarounds; if boot/status polling fails the block is left partially initialized; clock raising/lowering around init/test must match caller expectations.
- Study notes: compare v1.0 with v2.2/v4.2 to see how firmware layout and semaphore/fence protocols evolved.

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v2_2.c`
- Purpose: newer UVD resume/fence/semaphore support for RV7xx/Evergreen/Sumo/Cayman-era hardware.
- Important symbols/configuration: `uvd_v2_2_fence_emit()` writes both sequence and full fence address; `uvd_v2_2_semaphore_emit()` programs hardware semaphore low/high address registers; `uvd_v2_2_resume()` extends resume logic with firmware-visible `chip_id`.
- Dependencies/integration: falls back to `uvd_v1_0_resume()` for `CHIP_RV770`; otherwise depends on generic UVD resume and device-family enumeration from Radeon core.
- Risks: `chip_id` mapping is a hardcoded switch; unsupported families return `-EINVAL`. Address programming assumes exact firmware expectations for shifted low/high semaphore fields.
- Study notes: main value here is ABI/hardware protocol differences from v1.0, especially semaphore support and firmware chip identification.

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v3_1.c`
- Purpose: version-specific semaphore emission for UVD v3.1.
- Important symbols/configuration: same low/high address programming pattern as v2.2, but `UVD_SEMA_CMD` sets bit `0x80` in addition to wait/signal selection.
- Dependencies/integration: plugs into the same ring/semaphore abstraction as earlier UVD versions, using `nid.h` registers.
- Risks: behavior change is encoded as a literal command-bit difference; easy to miss if comparing only high-level call sites.
- Study notes: treat this as a protocol delta file rather than a full driver.

## `sources/bpf-next/drivers/gpu/drm/radeon/uvd_v4_2.c`
- Purpose: UVD v4.2 resume-time memory-controller programming.
- Important symbols/configuration: firmware header-aware offset (`+0x200` when `fw_header_present`), same three cache windows, 40-bit address programming, and `UVD_GP_SCRATCH4 = max_handles` when new header format is used.
- Dependencies/integration: called by higher-level UVD init for CIK-era hardware; uses `cikd.h`.
- Risks: firmware layout depends on `fw_header_present`; wrong flag means wrong cache base. No validation beyond the caller-provided firmware metadata.
- Study notes: this is another small version delta file; the key change is new firmware packaging rather than new runtime control flow.

## `sources/bpf-next/drivers/gpu/drm/radeon/vce.h`
- Purpose: private header exposing VCE MGCG toggles for v1.0 and v2.0 blocks.
- Important symbols/configuration: only forward declarations plus two enable/disable entry points.
- Dependencies/integration: included by Trinity DPM so power-state changes can toggle VCE clock gating while changing encode clocks.
- Risks: interface is minimal and versioned only by function name; caller must already know which implementation matches the ASIC.
- Study notes: use this as the link between DPM code and VCE block files.

## `sources/bpf-next/drivers/gpu/drm/radeon/vce_v1_0.c`
- Purpose: VCE v1.0 ring access, firmware signature loading, BO sizing, resume/start/init, and MGCG setup.
- Important symbols/configuration: firmware memory sizing constants; `struct vce_v1_0_fw_signature` describes signed firmware packaging; `vce_v1_0_load_fw()` picks per-chip nonce/signature blocks; `vce_v1_0_enable_mgcg()` and `vce_v1_0_init_cg()` program clock-gating registers.
- Dependencies/integration: uses Radeon VCE firmware blob (`rdev->vce_fw`), ring infrastructure, family IDs, and ring indices `TN_RING_TYPE_VCE1_INDEX`/`VCE2_INDEX`; Trinity DPM calls `vce_v1_0_enable_mgcg()`.
- Risks: firmware loading depends on an exact signed layout and supported chip-id list; resume/start use polling/timeouts with hard failure on status bits; ring initialization assumes both rings are valid and independently testable.
- Study notes: the signed-firmware packaging path is the most ABI-relevant part here; MGCG functions are the direct cross-file dependency for DPM.

## `sources/bpf-next/drivers/gpu/drm/radeon/vce_v2_0.c`
- Purpose: VCE v2.0 clock-gating policy and resume-time memory setup.
- Important symbols/configuration: separate helpers for software CG, dynamic CG, and full disable; `vce_v2_0_enable_mgcg()` currently hardwires `sw_cg = false`, preferring dynamic gating; `vce_v2_0_resume()` uses 40-bit BAR programming and enables trap interrupts.
- Dependencies/integration: used by newer Radeon ASIC paths; exported MGCG hook matches `vce.h`.
- Risks: debug-only `sw_cg` knob is dead code in normal flow; dynamic-vs-software gating differences are encoded in register bit twiddling with minimal abstraction.
- Study notes: compare with v1.0 to see the shift from firmware-signature/start logic to mostly gating/resume deltas in this excerpt.

## `sources/bpf-next/drivers/gpu/drm/renesas/Kconfig`
- Purpose: top-level Renesas DRM config aggregation.
- Important symbols/configuration: simply sources `rcar-du`, `rz-du`, and `shmobile` Kconfig trees.
- Dependencies/integration: build-time entry point for the Renesas GPU/DRM subtree.
- Risks: none in runtime terms; mis-sourcing would only affect config visibility.
- Study notes: use this to locate the R-Car DU feature toggles defined below.

## `sources/bpf-next/drivers/gpu/drm/renesas/Makefile`
- Purpose: top-level Renesas DRM build wiring.
- Important symbols/configuration: always builds `rcar-du/` and `rz-du/`; `shmobile/` is conditional on `CONFIG_DRM_SHMOBILE`.
- Dependencies/integration: ties subtree directories into the kernel build.
- Risks: unconditional `obj-y` for `rcar-du/` means internal per-file conditionals inside that directory control actual object inclusion.
- Study notes: read together with `rcar-du/Makefile` for full build composition.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/Kconfig`
- Purpose: feature matrix for the Renesas R-Car DU driver and its internal encoders/compositor helpers.
- Important symbols/configuration: `DRM_RCAR_DU` main tristate; optional booleans controlling CMM/LVDS/MIPI-DSI support with matching hidden `def_tristate` symbols; `DRM_RCAR_VSP` and `DRM_RCAR_WRITEBACK` depend on SoC/architecture and external VSP1 support.
- Dependencies/integration: selects KMS/display/GEM DMA helper stacks and bridge/panel/reset subsystems as needed.
- Risks: split user-visible boolean vs hidden tristate pattern means build outputs depend on combined settings; some defaults are architecture-specific (`ARM64` writeback/VSP defaults).
- Study notes: these options map directly to the `Makefile` conditionals and to runtime checks for CMM/LVDS/DSI/VSP features.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/Makefile`
- Purpose: build composition for the R-Car DU driver and its optional helper blocks.
- Important symbols/configuration: `rcar-du-drm-y` core object list; optional `rcar_du_vsp.o` and `rcar_du_writeback.o`; separate module objects for CMM, HDMI, LVDS, and MIPI DSI support.
- Dependencies/integration: driven by the Kconfig symbols above.
- Risks: trailing backslash after `rcar_du_plane.o` is stylistically odd but valid in kernel makefiles.
- Study notes: useful for identifying the core data path files in this subset: `drv`, `kms`, `group`, `crtc`, `plane`, `encoder`.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.c`
- Purpose: standalone driver for the R-Car Color Management Module, currently focused on 1D LUT programming and runtime power control.
- Important symbols/configuration: `struct rcar_cmm` stores MMIO base and LUT-enabled state; `rcar_cmm_setup()` enables/disables LUT and writes 256 RGB entries via `drm_color_lut_extract`; runtime PM wrappers `rcar_cmm_enable()`/`disable()` gate access.
- Dependencies/integration: exported symbols are consumed by the DU CRTC code; platform binding via `renesas,rcar-gen[23]-cmm`; runtime PM ensures the DU can sequence CMM around display enable/disable.
- Risks: TODO notes lack of LUT double-buffering, so updates may race active scanout; `rcar_cmm_disable()` blindly resets LUT state on powerdown, requiring the DU to replay configuration after every enable.
- Study notes: this is intentionally narrow. The integration contract is “enable device, then call setup, then disable when channel stops.”

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_cmm.h`
- Purpose: public DU-facing CMM API and configuration structure.
- Important symbols/configuration: `CM2_LUT_SIZE = 256`; `struct rcar_cmm_config` currently contains only LUT table input; stubbed inline helpers compile away CMM usage when `CONFIG_DRM_RCAR_CMM` is off.
- Dependencies/integration: included by DU core/CRTC code; wraps build-time optionality cleanly.
- Risks: disabled-build stubs return success for `enable/setup/disable`, so callers must not assume a real hardware side effect occurred.
- Study notes: good example of kernel optional-feature API design with `IS_ENABLED()`.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.c`
- Purpose: DRM CRTC implementation for DU channels, covering timing generation, clock selection/DPLL programming, CMM hookup, vblank/page-flip handling, atomic enable/disable/flush, and Gen3 CRC source support.
- Important symbols/configuration: `rcar_du_crtc_set_display_timing()` is the key hardware-programming path; `rcar_du_crtc_update_planes()` maps logical planes onto hardware priorities and group timing associations; `rcar_du_cmm_*` integrates gamma LUT validation/setup; `crtc_funcs_gen2/gen3` expose differing CRC capabilities.
- Dependencies/integration: depends on group management, plane state, VSP integration, LVDS/DSI clock helpers, CMM runtime API, and DRM atomic/vblank helpers. IRQ handler services per-CRTC status and page-flip completion.
- Risks: group restarts are used to apply routing/plane-association changes and may cause visible flicker; page-flip and vblank timeout paths manually complete events to avoid hangs; clock routing logic branches heavily on SoC feature masks and may be fragile for new variants.
- Study notes: read in three passes: timing/clock setup, atomic lifecycle, then IRQ/page-flip/CMM/CRC extras. The `rcrtc->initialized` guard explains why `.atomic_begin()` and `.atomic_enable()` can both call `rcar_du_crtc_get()` safely.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_crtc.h`
- Purpose: CRTC object/state definitions for the DU DRM driver.
- Important symbols/configuration: `struct rcar_du_crtc` bundles clocks, MMIO offset, page-flip/vblank synchronization primitives, optional CMM/VSP associations, and writeback connector; `struct rcar_du_crtc_state` adds CRC source config and output routing bits on top of `drm_crtc_state`.
- Dependencies/integration: shared by CRTC, KMS, group, and writeback code.
- Risks: several runtime invariants are implicit rather than encoded, such as `cmm` existing only when the matching CMM device/link was discovered.
- Study notes: use this header to understand cross-file ownership and where per-CRTC transient state lives.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.c`
- Purpose: top-level R-Car DU platform/DRM driver, including SoC capability tables, OF matching, probe/remove/shutdown, DMA mask selection, and PM suspend/resume.
- Important symbols/configuration: many `rcar_du_device_info` instances describe generation, feature bits, route topology, encoder counts, RPF count, and clock-routing masks per SoC; `rcar_du_probe()` allocates the DRM device, maps MMIO, sets DMA mask, initializes modeset, and registers the DRM device.
- Dependencies/integration: feeds `rcar_du_modeset_init()` with `device_info`; ties into DRM core (`drm_dev_register`, fbdev client setup) and Linux PM/device tree.
- Risks: platform behavior is data-driven by large static tables, so route/feature mistakes would surface as wrong runtime topology; DMA mask depends on VSP presence, which materially changes acceptable buffer addressing.
- Study notes: the static SoC tables are the core “configuration database” for the whole Renesas subset.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_drv.h`
- Purpose: shared driver-wide definitions for features, quirks, routing, device info, device object layout, and MMIO helpers.
- Important symbols/configuration: feature bits (`RCAR_DU_FEATURE_*`), output enum, `struct rcar_du_output_routing`, `struct rcar_du_device_info`, `struct rcar_du_device`, and inline helpers `rcar_du_has()`, `rcar_du_needs()`, `rcar_du_read()/write()`.
- Dependencies/integration: central header included by most DU source files; also embeds arrays for CRTCs/groups/CMMs/VSPs/bridges in the device object.
- Risks: `struct rcar_du_device` mixes discovery-time, topology, and runtime routing state; callers must respect the feature bits before touching optional members.
- Study notes: this is the DU equivalent of a subsystem schema header; most other Renesas files become easier after reading it first.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.c`
- Purpose: creates DRM encoders/connectors for DU outputs by discovering downstream panels or bridges from DT.
- Important symbols/configuration: `rcar_du_encoder_count_ports()` distinguishes single-port panel nodes from bridge pipelines; `rcar_du_encoder_init()` handles panel-bridge creation for DPAD, stores LVDS/DSI bridge pointers for later clock control, skips unusable LVDS outputs on Gen3, and builds a `drm_bridge_connector`.
- Dependencies/integration: uses OF graph, DRM bridge/panel helpers, and LVDS helper queries (`rcar_lvds_dual_link`, `rcar_lvds_is_connected`); outputs feed routing data in KMS/CRTC logic.
- Risks: DT topology is authoritative; missing bridge returns `-EPROBE_DEFER`, while some absent/disabled paths are silently skipped. LVDS outputs may be intentionally omitted even when their clocks are still needed elsewhere.
- Study notes: important for understanding how the abstract `routes[]` table becomes concrete DRM encoders.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_encoder.h`
- Purpose: minimal encoder wrapper tying a DRM encoder to an `enum rcar_du_output`.
- Important symbols/configuration: `struct rcar_du_encoder { base, output }` plus `to_rcar_encoder()` and init prototype.
- Dependencies/integration: used by KMS init and CRTC atomic-check routing collection.
- Risks: none beyond the output enum needing to stay consistent with routing tables.
- Study notes: small but important because the CRTC code recovers the logical output from this wrapper.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.c`
- Purpose: manages DU “group” resources shared by pairs of CRTCs: global/semi-global register setup, pin/routing configuration, clock-input routing, group start/stop/restart, and DPAD/VSP routing updates.
- Important symbols/configuration: `rcar_du_group_setup()` writes the family of `DEFR*`, `DORCR`, `DPTSR`, `DIDSR` registers; `rcar_du_group_start_stop()` restarts groups when necessary; `rcar_du_group_set_routing()` configures DPAD1 source and fixed output levels for inactive DPAD paths.
- Dependencies/integration: called by CRTC get/put/start/plane-update paths; depends on per-SoC feature bits/masks and on CRTC helper `rcar_du_crtc_dsysr_clr_set()`.
- Risks: many configuration bits only latch under display reset (`DRES`), forcing disruptive restarts; special-case handling for missing DU2 on some SoCs and Gen2/Gen3 differences makes this code topology-sensitive.
- Study notes: this file explains why plane reassignment and output routing can trigger flicker: hardware updates are group-scoped, not purely per-CRTC.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_group.h`
- Purpose: group object definition and exported group-management API.
- Important symbols/configuration: `struct rcar_du_group` holds channel masks, CMM presence, use counts, DPTSR plane assignment state, plane array, and restart flag.
- Dependencies/integration: shared by CRTC, plane, and KMS init code.
- Risks: `use_count`, `used_crtcs`, and `need_restart` are mutable coordination fields that rely on higher-level locking/atomic sequencing rather than internal encapsulation.
- Study notes: pairs with `rcar_du_group.c`; understanding `dptsr_planes` is important for plane allocation and flicker avoidance.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.c`
- Purpose: DU modeset/bootstrap layer: pixel-format table, framebuffer validation/creation, DMA GEM import policy, global atomic check/commit tail, encoder/VSP/CMM discovery, group/CRTC creation, and DRM mode_config setup.
- Important symbols/configuration: `rcar_du_format_infos[]` maps DRM formats to V4L2/fixed-function plane register settings; `rcar_du_fb_create()` validates pitch/alignment/chroma pitch rules; `rcar_du_modeset_init()` wires up groups, VSPs, CMMs, CRTCs, encoders, writeback, and default routing.
- Dependencies/integration: central orchestration point across `drv`, `group`, `crtc`, `plane`, `encoder`, `vsp`, and `cmm` modules; also hooks DRM mode_config and atomic helpers.
- Risks: format support differs materially by generation; VSP-backed vs direct-memory-backed paths change both DMA constraints and atomic-check behavior; DT parsing for VSP/CMM/encoder topology is strict and a common probe failure source.
- Study notes: for Renesas, this is the best high-level entry point after `rcar_du_drv.c`. The format table is also the ABI surface for userspace framebuffer formats.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_kms.h`
- Purpose: declarations for KMS init, dumb-buffer creation, GEM SG import, and the DU pixel-format descriptor.
- Important symbols/configuration: `struct rcar_du_format_info` carries DRM fourcc, V4L2 code, bytes-per-pixel, plane count, subsampling, and register encodings (`pnmr`, `edf`).
- Dependencies/integration: consumed heavily by plane setup/check logic and framebuffer creation.
- Risks: for Gen3-only formats, `pnmr`/`edf` may be zero by design; callers must already branch by hardware generation.
- Study notes: compact schema header; use it with `rcar_du_format_infos[]` in `rcar_du_kms.c`.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.c`
- Purpose: DRM plane implementation plus a software-only allocator for the DU’s limited hardware planes, format programming, scanout setup, and per-plane atomic properties.
- Important symbols/configuration: `rcar_du_atomic_check_planes()` computes group-local free hardware planes from atomic state and reallocates as needed; `__rcar_du_plane_setup()` programs format, geometry, scanout, and VSP-source-specific routing; `rcar_du_plane_reset()` initializes private state with `hwindex = -1`, memory source, and disabled colorkey.
- Dependencies/integration: relies on format metadata from `rcar_du_kms.c`, group restart/routing hooks, CRTC/group state, and DRM atomic helpers/properties.
- Risks: allocator serializes updates by locking all planes in affected groups, which is correct but expensive; some source changes require group restart because hardware latches only under reset; direct scanout rules for interlaced/32bpp/NV12-like formats encode undocumented hardware quirks.
- Study notes: this is the most hardware-specific Renesas file after the CRTC path. Focus on allocator logic first, then on `rcar_du_plane_setup_scanout()` for ABI-visible layout constraints.

## `sources/bpf-next/drivers/gpu/drm/renesas/rcar-du/rcar_du_plane.h`
- Purpose: DU plane object/private state definitions and helper declarations.
- Important symbols/configuration: defines hardware-vs-KMS plane counts, `enum rcar_du_plane_source`, `struct rcar_du_plane`, and `struct rcar_du_plane_state` with format pointer, hardware plane index, source, and colorkey.
- Dependencies/integration: shared between plane allocator/setup code and KMS/CRTC callers.
- Risks: `hwindex` uses `-1` sentinel in an `int`, so callers must handle signed semantics carefully when building masks.
- Study notes: read this before `rcar_du_plane.c` to keep straight the distinction between KMS planes, hardware planes, and live VSP-fed sources.
