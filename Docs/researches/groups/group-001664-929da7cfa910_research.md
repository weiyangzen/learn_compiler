## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.c`
- Purpose: boot/resume hardware state readout and sanitization for i915 display. `intel_modeset_setup_hw_state()` acquires `POWER_DOMAIN_INIT`, reads live CRTC/plane/encoder/connector state, repairs inconsistent BIOS/resume leftovers, then normalizes power/watermark/DPLL state.
- Important symbols: `intel_modeset_readout_hw_state()`, `intel_sanitize_all_crtcs()`, `intel_sanitize_encoder()`, `intel_crtc_disable_noatomic_*()`, `intel_crtc_copy_hw_to_uapi_state()`, plus joiner/portsync helpers (`get_transcoder_pipes()`, `get_portsync_pipes()`).
- Dependencies: DRM atomic state helpers, vblank/power-domain helpers, DPLL/watermark/CDCLK/BW/DBUF/FBC/PMDemand subsystems, PCH/display WA code, OpRegion notification, Type-C link-reset checks, encoder/connector `get_hw_state()` and `sync_state()` hooks.
- Integration role: bridges raw register readout into coherent software state so later atomic commits can treat inherited display state as valid. It also updates connector masks, LUT/CTM blobs, per-plane rates, min CDCLK, PMDemand clocks, and vblank/DMC state before normal runtime operation.
- Risks: heavy dependence on hook correctness; `FIXME` notes show partial plane readout and `NULL` atomic state passed into some encoder disable hooks; sanitization ordering is subtle for joiner/port-sync and Type-C HPD timing; bogus BIOS/DPLL handling intentionally clamps to “off,” which avoids worse corruption but can blank outputs.
- Study notes: read this as a state machine in phases: early WAs/VGA off, readout, connector atomic sync, per-encoder cleanup, per-CRTC forced shutdown, then watermark/power cleanup. The noatomic disable path is a key recovery path distinct from normal atomic modesets.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_setup.h`
- Purpose: public declaration for hardware-state setup entrypoint.
- Important symbols: `intel_modeset_setup_hw_state(struct intel_display *, struct drm_modeset_acquire_ctx *)`.
- Dependencies: only forward declarations for `intel_display` and DRM modeset acquire context.
- Integration role: lets higher-level display init call the readout/sanitize pipeline without exposing internal helpers.
- Risks/study notes: minimal header; implementation complexity is entirely in the `.c` file.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_verify.c`
- Purpose: post-modeset verification layer that cross-checks software atomic state against live hardware state and internal consistency.
- Important symbols: `intel_modeset_verify_crtc()`, `intel_modeset_verify_disabled()`, `verify_crtc_state()`, `verify_encoder_state()`, `verify_connector_state()`, `intel_pipe_config_sanity_check()`.
- Dependencies: DRM atomic iteration helpers, CRTC state dump/compare helpers, watermark/DPLL verification, FDI dotclock calculation, encoder `get_hw_state()` and config readout.
- Integration role: debug/validation path after modesets. It verifies connector attachment, encoder enablement, actual pipe activity, and pipe configuration equivalence, then dumps mismatches for diagnosis.
- Risks: allocates fresh hardware state and re-reads registers, so verification quality depends on readout fidelity; some platform exceptions are hardcoded (`i830` active-pipe quirk); warnings detect but do not recover.
- Study notes: useful companion to `intel_modeset_setup.c`: setup makes inherited state safe, verify checks steady-state correctness after later commits.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_modeset_verify.h`
- Purpose: exports verification entrypoints.
- Important symbols: `intel_modeset_verify_crtc()`, `intel_modeset_verify_disabled()`.
- Dependencies/integration: consumed by atomic/display code that wants consistency checks around CRTC enable/disable transitions.
- Risks/study notes: interface is intentionally narrow; all interesting logic remains private.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.c`
- Purpose: ACPI OpRegion implementation for BIOS/firmware mailbox communication, VBT/EDID retrieval, ACPI event integration, backlight ASLE handling, and SWSCI notifications.
- Important symbols/config: packed mailbox structs (`opregion_header`, `opregion_acpi`, `opregion_swsci`, `opregion_asle`, `opregion_asle_ext`), mailbox bits (`MBOX_*`), SWSCI function encodings, `intel_opregion_setup()`, `intel_opregion_notify_encoder()`, `intel_opregion_get_vbt()`, `intel_opregion_get_edid()`, suspend/resume/register hooks.
- Dependencies: ACPI notifier/video, PCI config space (`ASLS`, `SWSCI`), DMI quirks, memremap/memunmap, backlight helpers, EDID validation/allocation, BIOS/VBT validation, workqueues for ASLE interrupts.
- Integration role: firmware-facing side channel for display hotkeys/power/backlight/panel metadata. It seeds VBT fallback data, exposes debugfs dump, and informs BIOS of adapter/encoder power transitions.
- Risks: firmware ABI is fragile and platform-specific; several paths trust BIOS-provided timeouts/bitmaps but clamp them defensively; SWSCI port numbering is explicitly “bizarre”; mailbox callbacks are partially unsupported and return failure bits; DMI quirks decide whether to trust OpRegion panel type/VBT.
- Study notes: split mentally into four roles: discovery/setup, mailbox RPC (`swsci()`), asynchronous ASLE work handling, and lifecycle hooks (register/resume/suspend/cleanup). The VBT path first tries RVDA, then mailbox #4.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_opregion.h`
- Purpose: public OpRegion API with `CONFIG_ACPI` gating.
- Important symbols: setup/cleanup/register/unregister, suspend/resume, ASLE presence/interrupt, encoder/adapter notification, panel type/EDID/VBT accessors, headless SKU query, debugfs registration.
- Dependencies: `pci_power_t`, forward declarations for display/connector/encoder.
- Integration role: hides ACPI-conditional implementation behind inline stubs when ACPI is disabled.
- Risks/study notes: callers can use the API unconditionally; non-ACPI builds silently degrade to no-op or “not present.”

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_oprom_regs.h`
- Purpose: MMIO register definitions for option ROM / SPI static-region access.
- Important symbols: `PRIMARY_SPI_TRIGGER`, `PRIMARY_SPI_ADDRESS`, `PRIMARY_SPI_REGIONID`, `SPI_STATIC_REGIONS`, `OROM_OFFSET`, and masks `OPTIONROM_SPI_REGIONID_MASK`, `OROM_OFFSET_MASK`.
- Dependencies: `_MMIO` and `REG_GENMASK` register-definition macros.
- Integration role: low-level register ABI header for code that needs option ROM location/region metadata.
- Risks/study notes: header only; actual semantics depend on users elsewhere. New copyright year suggests recent addition or extraction.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.c`
- Purpose: legacy overlay plane implementation, including format/scaling validation, register programming, IOCTL handlers, attribute/gamma control, and parent-interface delegation for buffer pinning/interrupt recovery.
- Important symbols/config: `overlay_registers`, static polyphase coefficients, `intel_overlay_put_image_ioctl()`, `intel_overlay_attrs_ioctl()`, `intel_overlay_do_put_image()`, `overlay_cmd_reg()`, format/subsampling helpers, color-key conversion macros.
- Dependencies: DRM GEM and FourCC, MMIO register programming, `intel_parent_overlay_*()` interface, panel fitter registers for pfit-aware destination adjustment, frontbuffer tracking bits, display restore pin counter.
- Integration role: userspace-visible old overlay path outside modern universal planes. It validates source/destination geometry, programs HW overlay registers, and coordinates with a parent backend for VMA/pin/interrupt handling.
- Risks: old hardware-specific path with many format/alignment limits and manual register sequencing; uses global modeset locking; active overlay blocks gamma updates; pfit interaction is heuristic; error handling depends on parent overlay callbacks being robust.
- Study notes: two main flows matter: image submission and attribute/gamma control. Validation is front-loaded in `check_overlay_*()` helpers before `intel_overlay_do_put_image()` touches hardware.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_overlay.h`
- Purpose: exported overlay API.
- Important symbols: setup/cleanup/availability/reset, switch-off, image and attribute IOCTL handlers.
- Dependencies/integration: used by DRM ioctl plumbing and display init/teardown.
- Risks/study notes: slim wrapper; overlay remains optional via `intel_overlay_available()`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.c`
- Purpose: panel fixed-mode management, DRRS/VRR-aware mode selection, EDID/VBT fixed-mode ingestion, panel follower registration, backlight/panel lifecycle, and connector-side panel detect/prepare hooks.
- Important symbols: `intel_panel_fixed_mode()`, `intel_panel_compute_config()`, `intel_panel_add_edid_fixed_modes()`, `intel_panel_add_vbt_*_fixed_mode()`, `intel_panel_register()`, `intel_panel_prepare()/unprepare()`.
- Dependencies: DRM mode lists and EDID, backlight subsystem, VBT panel data, DRRS/VRR helpers, connector `kdev`/fwnode, DRM panel follower API.
- Integration role: encapsulates all “fixed internal panel” policy. It chooses which panel mode to advertise/use, constrains requested modes to fixed timings, and bridges i915 connectors to generic DRM panel followers after late registration.
- Risks: mode selection has policy quirks around VRR and alternate DRRS modes; panel follower registration is deferred because `kdev` is unavailable earlier; state sync for already-enabled inherited panels is best-effort and intentionally late.
- Study notes: fixed modes live on `connector->panel.fixed_modes`; compute path copies a chosen fixed mode into `adjusted_mode`, optionally modifying `vtotal` for VRR instead of changing the selected mode itself.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_panel.h`
- Purpose: panel helper API for mode selection, registration, and power notifications.
- Important symbols: init/fini/register/unregister, mode/fixed-mode helpers, detect/use_ssc, compute/validate, VBT/EDID fixed-mode adders, prepare/unprepare.
- Dependencies/integration: central header for LVDS/eDP/DSI panel-related paths.
- Risks/study notes: no implementation logic here; useful map of available panel operations.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.c`
- Purpose: wrapper layer over `display->parent` function-pointer interfaces, translating display-driver-specific call sites into a uniform local API.
- Important symbols: grouped wrappers for `dpt`, `frontbuffer`, `hdcp`, `irq`, `overlay`, `panic`, `pc8`, `pcode`, `rps`, `stolen`, `vma`, and generic feature queries.
- Dependencies: `drm/intel/display_parent_interface.h`, `intel_display_core.h`, and the existence of populated `display->parent` subinterfaces.
- Integration role: decouples display code from the exact parent object layout and lets submodules call `intel_parent_*()` rather than dereferencing nested function tables directly.
- Risks: several wrappers assume subinterfaces exist; some guard with `drm_WARN_ON_ONCE`, others do not, so missing parent plumbing can become NULL-deref territory if contracts are violated.
- Study notes: mostly mechanical, but important architecturally: overlay and stolen-memory code in this subset rely heavily on these wrappers.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_parent.h`
- Purpose: declarations for the parent-wrapper façade.
- Important symbols: one exported wrapper per parent-interface operation, grouped by subsystem.
- Dependencies/integration: included wherever display code needs parent services without direct parent-struct knowledge.
- Risks/study notes: header reveals subsystem partitioning of the parent interface and is a good map for backend ownership boundaries.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.c`
- Purpose: PCH type detection and south-display clock-gating initialization.
- Important symbols/config: device ID masks/types, `enum intel_pch` mapping in `intel_pch_type()`, fake south-display detection in `intel_pch_fake_for_south_display()`, virtualized fallback in `intel_virt_detect_pch()`, `intel_pch_detect()`, `intel_pch_init_clock_gating()`.
- Dependencies: PCI ISA bridge scanning, platform feature flags in `display->platform`, MMIO register programming for south display chicken/clock-gate registers.
- Integration role: decides which south-display programming model applies, including fake “same-die PCH” values for DG/MTL/LNL-class platforms, and sets platform-specific clock-gating workarounds.
- Risks: platform identification is table-driven and brittle to new IDs; virtualization heuristics “guess” a PCH from GPU platform when the real bridge is absent; wrong PCH type cascades into incorrect display programming.
- Study notes: separate the problem into detection and per-PCH WA programming. Detection prefers real ISA bridge IDs, then virtualization guesses, then fake same-die PCHs.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch.h`
- Purpose: PCH enum/macros and public API.
- Important symbols: `enum intel_pch`, `INTEL_PCH_TYPE()`, `HAS_PCH_*()` macros, `HAS_PCH_SPLIT()`, detect/init_clock_gating declarations.
- Dependencies/integration: used broadly by PCH display/refclk code to branch on south-display compatibility groups.
- Risks/study notes: enum ordering is semantically important; comment explicitly requires compatibility-based insertion rather than append-only growth.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.c`
- Purpose: PCH transcoder/FDI-side enable, disable, readout, and sanitization logic for split-PCH platforms.
- Important symbols: `ilk_pch_*()` enable/disable/get_config paths, `lpt_pch_*()` paths, `intel_pch_sanitize()`, M/N helpers, assertions for disabled ports/transcoder state, IBX port-sanitize helpers.
- Dependencies: FDI training/control, PCH DPLL selection, port enable detectors for DP/HDMI/CRT/LVDS/SDVO, transcoder/DP control registers, panel power-sequencer unlock assertions.
- Integration role: owns the south-display half of modeset sequencing on Ironlake/CPT/LPT families: training FDI, programming PCH transcoders, handling DP transcoding bits, reading back active state, and cleaning BIOS transcoder-select leftovers.
- Risks: ordering is strict; asserts document hardware requirements (FDI, DPLL, ports off before disable, PPS unlock before timing writes). Readout and sanitize paths depend on register fields that differ by PCH generation.
- Study notes: two families exist here: ILK/CPT with per-pipe PCH transcoders, and LPT with a single PCH transcoder on `PIPE_A`.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_display.h`
- Purpose: exported PCH display/transcoder API, gated on `I915`.
- Important symbols: PCH transcoder presence/query, ILK/LPT enable-disable-get_config functions, M/N getters, sanitize hook.
- Dependencies/integration: consumers can build without full I915 by getting inline no-op stubs.
- Risks/study notes: note the typo in exported name `intel_has_pch_trancoder`; that spelling is part of the interface here.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.c`
- Purpose: reference-clock setup for split-PCH platforms, especially SSC/iCLKIP/CLKOUT_DP and LPT SBI-mediated programming.
- Important symbols: `intel_init_pch_refclk()`, `lpt_program_iclkip()`, `lpt_get_iclkip()`, `lpt_disable_clkout_dp()`, `ilk_init_pch_refclk()`, `lpt_init_pch_refclk()`, plus LPT mPHY/clock-bending helpers.
- Dependencies: SBI read/write/lock API, south-display MMIO registers, panel SSC policy from `intel_panel_use_ssc()`, DPLL state inspection, per-platform PCH macros.
- Integration role: programs reference clocks used by PCH display blocks and certain panel/FDI paths, while preserving BIOS-selected SSC sources when already in use by active PLLs.
- Risks: hardware sequencing is delay-sensitive (`udelay()`-based) and documented as workaround-heavy; comments admit runtime clock hierarchy is incomplete, so some references stay enabled conservatively; wrong SSC decisions can destabilize display links.
- Study notes: LPT uses SBI-side programmable clocks; ILK/CPT use `PCH_DREF_CONTROL` source selection. The code distinguishes “panel present,” “CPU eDP present,” and “PLL already using SSC.”

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pch_refclk.h`
- Purpose: declarations for PCH refclk helpers with `I915`-gated no-op stubs.
- Important symbols: `lpt_program_iclkip()`, `lpt_disable_iclkip()`, `lpt_get_iclkip()`, `lpt_iclkip()`, `intel_init_pch_refclk()`, `lpt_disable_clkout_dp()`.
- Dependencies/integration: used by PCH display bring-up/readout code.
- Risks/study notes: header clearly splits generic init from LPT-specific runtime helpers.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.c`
- Purpose: panel fitter configuration/validation for both PCH-era CPU fitters and older GMCH fitters, including scaling policy and hardware register programming/readout.
- Important symbols: `intel_pfit_compute_config()`, `pch_panel_fitting()`, `gmch_panel_fitting()`, `intel_pfit_mode_valid()`, `ilk_pfit_enable()/disable()/get_config()`, `i9xx_pfit_enable()/disable()/get_config()`.
- Dependencies: DRM rectangles/scaling helpers, connector scaling mode, display version/platform checks, LVDS/PFIT register definitions, scaler validation on newer hardware.
- Integration role: translates connector scaling policy into CRTC fitter state, validates geometry/timing restrictions, and programs or reads hardware-specific panel fitter registers during modesets/readout.
- Risks: many generation-specific limitations; pre-SKL checks manually enforce centering, no cloning, source-size maxima, and restricted downscale ratio; GMCH path mutates adjusted timings directly and does not support downscaling on several generations.
- Study notes: there are two separate models: GMCH pfit rewrites mode timings/borders, while PCH/CPU pfit keeps mode timings and defines a destination window. SKL+ largely delegates validity to scaler code.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit.h`
- Purpose: public pfit API and mode-valid hook.
- Important symbols: compute, enable/disable/get_config for ILK and i9xx, `intel_pfit_mode_valid()`.
- Dependencies/integration: consumed by mode-setup and readout code.
- Risks/study notes: concise map of fitter entrypoints by hardware family.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pfit_regs.h`
- Purpose: panel-fitter register definitions for GMCH and CPU fitters.
- Important symbols/config: `PFIT_CONTROL`, `PFIT_PGM_RATIOS`, `PFIT_AUTO_RATIOS`, `PF_CTL`, `PF_WIN_POS`, `PF_WIN_SZ`, `PF_VSCALE`, `PF_HSCALE`, and many bitfield macros for scaling/filter/pipe selection.
- Dependencies: register-definition macros from `intel_display_reg_defs.h`.
- Integration role: ABI header for all pfit programming/readout code.
- Risks/study notes: generated semantics depend on exact field macros; there appears to be a probable macro typo for `PF_FILTER_EDGE_*` using `PF_FILTER_EDGE_MASK`, which is not defined in the shown file.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.c`
- Purpose: pipe CRC source selection, validation, enable/disable, and workarounds for debugfs CRC capture across many Intel display generations.
- Important symbols: `pipe_crc_sources[]`, per-generation `*_pipe_crc_ctl_reg()` builders, `intel_crtc_set_crc_source()`, `intel_crtc_verify_crc_source()`, `intel_crtc_enable_pipe_crc()`, `intel_crtc_disable_pipe_crc()`, `intel_crtc_crc_setup_workarounds()`.
- Dependencies: DRM CRC framework, MMIO CRC control registers, IRQ synchronization, power-domain get/put, atomic commits for PSR/workaround toggling, encoder inspection for AUTO source.
- Integration role: user-facing debug/test facility. It validates source names, powers the pipe, installs required workarounds, programs the hardware CRC tap point, and tears it down cleanly.
- Risks: source availability varies sharply by generation; some sources are deliberately rejected due to broken hardware behavior (g4x DP CRC); enabling CRC can force internal modeset changes via atomic commit; valleyview/cherryview need symbol-stability tweaks and reset undo paths.
- Study notes: the main design split is “string/API handling” versus “per-generation register encoding.” AUTO source is resolved by inspecting attached encoders, not by hardware default behavior.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc.h`
- Purpose: exported pipe CRC API with `CONFIG_DEBUG_FS` stubs.
- Important symbols: init, set/verify source, enumerate sources, enable/disable functions.
- Dependencies/integration: lets DRM core/debugfs code call into i915 CRC support only when enabled.
- Risks/study notes: non-debug builds replace most entrypoints with NULL/no-op, so callers must respect the config-dependent interface shape.

## `sources/bpf-next/drivers/gpu/drm/i915/display/intel_pipe_crc_regs.h`
- Purpose: register/bitfield definitions for CRC control, expected values, and result capture across generations.
- Important symbols/config: `PIPE_CRC_CTL()`, source masks for SKL/IVB/ILK/VLV/I9XX, expected CRC registers, result registers, generation-specific aliases (`PIPE_CRC_EXP_*`, `PIPE_CRC_RES_*`).
- Dependencies: MMIO helper macros.
- Integration role: low-level ABI header used by CRC programming and capture paths.
- Risks/study notes: many aliases are generation-specific; careful review is needed because several IVB macros in the shown file map `EXP_4/EXP_5` to the `_EXP_2_*` addresses, which looks suspicious and may be intentional aliasing or a copy/paste bug.
