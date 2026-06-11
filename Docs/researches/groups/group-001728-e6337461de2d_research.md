## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/dfp.c`
- Purpose: NV04-era digital flat-panel encoder implementation for TMDS/LVDS, covering head binding, mode programming, DPMS, panel scaling, and optional external TMDS slave setup.
- Important symbols/configuration: `nv04_dfp_get_bound_head()`, `nv04_dfp_bind_head()`, `nv04_dfp_disable()`, `nv04_dfp_update_fp_control()`, `nv04_dfp_mode_set()`, `nv04_dfp_commit()`, `nv04_lvds_dpms()`, `nv04_tmds_dpms()`, `nv04_tmds_slave_init()`. `FP_TG_CONTROL_ON/OFF` and `is_fpc_off()` centralize flat-panel timing-generator state checks.
- Dependencies/integration: Uses DRM encoder helper hooks, `nv04_display(dev)->mode_reg.crtc_reg[]` shadow state, BIOS script helpers (`run_tmds_table`, `call_lvds_script`, `nouveau_bios_parse_lvds_table`), RAMDAC/MMIO helpers from `hw.h`, and optional I2C encoder hooks for off-chip TMDS (`sil164` path).
- Risks: Heavy chipset-specific bit-twiddling and BIOS-behavior assumptions; DPMS/reference counting via `fp_users` is easy to desync; aspect scaling relies on fixed-point math and register semantics that vary by generation; off-chip TMDS head detection is explicitly inaccurate.
- Study notes: Trace lifecycle as `create -> prepare -> mode_set -> commit -> dpms`; compare `mode_reg` shadow writes versus direct `NVWriteRAMDAC()` writes; note how LVDS and TMDS diverge mainly in scripts, dual-link detection, and slave transmitter init.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.c`
- Purpose: Top-level NV04 display-engine setup/teardown, connector/encoder discovery from VBIOS DCB, suspend/resume handling, and encoder-to-connector lookup.
- Important symbols/configuration: `nv04_encoder_get_connector()`, `nv04_display_create()`, `nv04_display_init()`, `nv04_display_fini()`, `nv04_display_destroy()`. `dev->driver_features &= ~DRIVER_ATOMIC` disables atomic KMS exposure on pre-NV50.
- Dependencies/integration: Builds CRTCs and encoders by dispatching to `nv04_crtc_create`, `nv04_dac_create`, `nv04_dfp_create`, `nv04_tv_create`, `nv17_tv_create`; manages flip event object `disp->flip`; repins framebuffer/cursor BOs on resume; initializes overlay support.
- Risks: Object creation is best-effort and silently skips some failures; suspend/resume correctness depends on every CRTC/encoder `save`/`restore` implementation; teardown assumes saved pre-driver state is still restorable.
- Study notes: This file is the orchestration hub for `dispnv04`; read it first to understand how DCB entries map to connectors/encoders and where saved display state is captured.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/disp.h`
- Purpose: Shared NV04 display data structures, inline hardware-generation predicates, and function declarations for the `dispnv04` subsystem.
- Important symbols/configuration: `struct nv04_crtc_reg`, `struct nv04_mode_state`, `struct nv04_display`, `enum nv04_fp_display_regs`; generation helpers `nv_two_heads()`, `nv_gf4_disp_arch()`, `nv_two_reg_pll()`, `nv_match_device()`.
- Dependencies/integration: `nv04_display(dev)` exposes `nouveau_display(dev)->priv`; state structs are consumed throughout `hw.c`, DFP/TV code, and CRTC save/restore paths; includes BIOS init helper wrapper `nouveau_bios_run_init_table()`.
- Risks: `nv04_crtc_reg` is a large, generation-sensitive register image; readers must know which fields are valid on which chip families. Inline hardware predicates encode policy via device IDs and can be easy to misapply.
- Study notes: This header is the schema for saved/restored display state. Cross-reference every field with the load/save functions in `hw.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.c`
- Purpose: Low-level NV04 display hardware access helpers plus full VGA/RAMDAC/PTV state save/restore and PLL decoding utilities.
- Important symbols/configuration: VGA helpers (`NVWriteVgaSeq`, `NVReadVgaGr`, `NVSetOwner`, `NVBlankScreen`), PLL path (`nouveau_hw_get_pllvals()`, `nouveau_hw_pllvals_to_clk()`, `nouveau_hw_get_clock()`), font save/restore (`nouveau_hw_save_vga_fonts()`), full state save/load (`nouveau_hw_save_state()`, `nouveau_hw_load_state()`).
- Dependencies/integration: Works against `nv04_mode_state`/`nv04_crtc_reg`; uses `nvif` register access, BIOS PLL tables, clock programming via `nvkm_clk`, and many register constants from `nvreg.h`.
- Risks: Save/restore order is hardware-critical; comments document lockups on bad VPLLs, early FP clock access, and retrace-sensitive register writes. Bugs here can break suspend/resume, VT restore, or even hang hardware.
- Study notes: Separate mental model into four buckets: PLL decoding, VGA font preservation, VGA/extended CRTC save-restore, and RAMDAC/PTV state save-restore. The comments are essential, not decorative.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/hw.h`
- Purpose: Inline MMIO helpers/macros for NV04 display blocks and declarations for the state-management routines in `hw.c`.
- Important symbols/configuration: Bitfield macros `MASK()` and `XLATE()`, inline accessors for PCRTC/PRAMDAC/PRMVIO/PRMCIO, TMDS helper accessors `nv_read_tmds()`/`nv_write_tmds()`, palette/VGA locking helpers, cursor and pitch helpers.
- Dependencies/integration: Consumed across DFP, TV, overlay, and CRTC code; bridges high-level display logic to raw register programming using `nvif`.
- Risks: Many helpers silently embed generation-specific behavior, especially `NVReadPRMVIO`/`NVWritePRMVIO` owner semantics and cursor/fb alignment quirks. Misusing these in new code can address the wrong head/register bank.
- Study notes: Treat this as the display MMIO vocabulary. Understanding `NVSetOwner`, CRTC lock helpers, and TMDS/VGA access patterns is prerequisite for reading the rest of `dispnv04`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/Kbuild`
- Purpose: Builds optional I2C slave-encoder modules for NV04 display support.
- Important symbols/configuration: `obj-$(CONFIG_DRM_NOUVEAU_CH7006) += ch7006.o`, `obj-$(CONFIG_DRM_NOUVEAU_SIL164) += sil164.o`; `ch7006-y` and `sil164-y` define per-module object lists.
- Dependencies/integration: Controls whether off-chip TV encoder (`ch7006`) and TMDS transmitter (`sil164`) support are linked and available for `nouveau_i2c_encoder_init()`.
- Risks: Misconfigured kernel options remove runtime support paths that higher-level code assumes may exist.
- Study notes: This is the build-time switchboard for external display encoder support in `dispnv04/i2c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_drv.c`
- Purpose: DRM/I2C driver glue for the Chrontel CH7006 external TV encoder, including mode validation, programming, detection, properties, and module registration.
- Important symbols/configuration: Encoder ops `ch7006_encoder_*`, I2C driver hooks `ch7006_probe/remove/resume`, `ch7006_encoder_init()`. Module params `ch7006_tv_norm`, `ch7006_scale`, `ch7006_debug` affect defaults and logging.
- Dependencies/integration: Relies on `ch7006_priv.h` helpers/state, `nouveau_i2c_encoder` wrapper model, DRM TV properties, and low-level register programming functions in `ch7006_mode.c`.
- Risks: Property handling is stateful and sometimes rejected unless DPMS is off; mode support is table-driven and intentionally rejects custom timings; probe/resume include undocumented magic write `0x3d <- 0`.
- Study notes: This file is mostly policy and DRM plumbing. The actual timing/register math lives in `ch7006_mode.c`.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_mode.c`
- Purpose: CH7006 timing tables, norm tables, fixed-point signal calculations, and register-state serialization helpers.
- Important symbols/configuration: `ch7006_tv_norm_names`, `ch7006_tv_norms`, `ch7006_modes`, `ch7006_lookup_mode()`, setup helpers `ch7006_setup_levels/subcarrier/pll/power_state/properties`, raw I2C access/state load-save helpers.
- Dependencies/integration: Consumed by `ch7006_drv.c`; uses `fixed` arithmetic and register-field macros from `ch7006_priv.h`; table contents encode valid modes per TV norm and scale option.
- Risks: Large table-driven hardware programming with undocumented or inferred values; PLL search is brute-force and assumes static chip limits; fixed-point math and property interpolation can be fragile if extended.
- Study notes: The most important idea is that CH7006 mode support is not generic DRM timing programming; it is a lookup-and-specialize model over carefully curated timing tables.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/ch7006_priv.h`
- Purpose: Private types, register definitions, bitfield macros, and helper prototypes for the CH7006 driver stack.
- Important symbols/configuration: `struct ch7006_priv`, `struct ch7006_mode`, `struct ch7006_tv_norm_info`, `struct ch7006_state`; macros like `bitf`, `bitfs`, `setbitf`, `round_fixed`, register constants `CH7006_*`.
- Dependencies/integration: Shared by both `ch7006_drv.c` and `ch7006_mode.c`; depends on public `dispnv04/i2c/ch7006.h` parameter definitions and DRM mode types.
- Risks: Dense macro layer hides bit packing/unpacking details; register layout is effectively the CH7006 ABI for this driver, so accidental edits have outsized impact.
- Study notes: Read this before `ch7006_mode.c`; it defines both the fixed-point utility model and the complete register namespace.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/i2c/sil164_drv.c`
- Purpose: Driver for Silicon Image SiI164 external TMDS transmitter, handling detect/save/restore/dpms/mode_set and optional dual-link slave discovery.
- Important symbols/configuration: `struct sil164_priv`, register constants `SIL164_*`, helpers `sil164_init_state()`, `sil164_set_power_state()`, encoder ops `sil164_encoder_*`, slave detection via `sil164_detect_slave()`.
- Dependencies/integration: Exposed to main DFP code through `nouveau_i2c_encoder`; configured by `nv04_tmds_slave_init()` in `dfp.c`; uses DRM debug KMS logging and raw I2C access.
- Risks: Detection is minimal and power/state programming is register-driven with sparse validation; dual-link support depends on successful probe of a secondary I2C address and mode clock threshold logic.
- Study notes: This is a lean transmitter driver: detect device, optionally find second slave, then map DRM mode/DPMS actions to a handful of SiI164 control registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/nouveau_i2c_encoder.c`
- Purpose: Generic wrapper for attaching a DRM encoder to an I2C slave encoder device and forwarding common helper callbacks.
- Important symbols/configuration: `nouveau_i2c_encoder_init()`, wrapper hooks `nouveau_i2c_encoder_mode_fixup()`, `nouveau_i2c_encoder_detect()`, `nouveau_i2c_encoder_save()`, `nouveau_i2c_encoder_restore()`.
- Dependencies/integration: Dynamically loads I2C driver modules, creates `i2c_client`, calls slave-specific `encoder_init`, and stores `encoder_i2c_funcs` used by NV04 TV/DFP code.
- Risks: Error handling depends on I2C core behavior; module refcounting and client unregister ordering are correct but subtle; callers must ensure slave drivers populate all required hooks.
- Study notes: This file is the abstraction boundary between nouveau display code and external encoder mini-drivers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/nvreg.h`
- Purpose: Register and bitfield definitions for legacy NVIDIA display/GPU blocks used by `dispnv04`.
- Important symbols/configuration: Address-space constants for PMC/PBUS/PCRTC/PRAMDAC/PTV/etc., VGA CRTC indices, FP timing registers, TMDS access registers, TV/overlay blocks, and many per-bitfield definitions.
- Dependencies/integration: Core register dictionary used by `hw.*`, DFP/TV code, overlay code, and state save/restore logic.
- Risks: This is effectively the hardware ABI for the whole legacy display path; mistakes here misprogram hardware everywhere. Several definitions represent inferred semantics rather than vendor-documented contracts.
- Study notes: Use it as a reference, not a narrative. When reading code, map magic register writes back here to understand block ownership and field meaning.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/overlay.c`
- Purpose: Legacy overlay plane support for NV04/NV10-class hardware, including update/disable paths, per-generation programming, and color/CSC-style user properties.
- Important symbols/configuration: `struct nouveau_plane`, supported `formats[]`, NV10 path `nv10_update_plane()`/`nv10_set_params()`, NV04 path `nv04_update_plane()`, init entrypoints `nv10_overlay_init()`, `nv04_overlay_init()`, `nouveau_overlay_init()`.
- Dependencies/integration: Uses DRM universal planes, pins framebuffer BOs into VRAM, programs PVIDEO registers from `nvreg.h`, and exposes legacy color properties like colorkey/brightness/hue/saturation.
- Risks: Old non-atomic plane hooks, direct BO pin/unpin, no sophisticated synchronization, and generation-split scaling logic. Format support is narrow and validation is manual.
- Study notes: The file cleanly separates NV04 and NV10+ overlay hardware. Follow `verify_scaling()` first, then the per-generation register programming sequences.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvmodesnv17.c`
- Purpose: Static TV norm definitions, filter/rescaler math, TV state load/save helpers, and mode lists for NV17-era internal TV encoder paths.
- Important symbols/configuration: `nv17_tv_norm_names`, `nv17_tv_norms`, `nv17_tv_modes`, filter coefficient tables `fparams`, helpers `tv_setup_filter()`, `nv17_tv_state_save/load()`, `nv17_tv_update_properties()`, `nv17_tv_update_rescaler()`, `nv17_ctv_update_rescaler()`.
- Dependencies/integration: Consumed by `tvnv17.c`; uses `tvnv17.h` structures/macros, DFP FP-scaler registers for component-TV modes, and PTV register access helpers.
- Risks: Substantial empirical math and undocumented hardware behavior; filter coefficient generation is complex fixed-point polynomial logic that would be easy to break with refactors.
- Study notes: This file contains the signal-processing heart of NV17 TV output. Low-definition TV modes use PTV filters; component/CTV modes repurpose flat-panel scaling registers.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv04.c`
- Purpose: NV04 path for external TV encoders, primarily CH7006, integrating DRM encoder lifecycle with I2C slave control and TV-specific PLL/DAC binding.
- Important symbols/configuration: `nv04_tv_encoder_info[]` describes probed CH7006 config; main hooks are `nv04_tv_identify()`, `nv04_tv_dpms()`, `nv04_tv_prepare()`, `nv04_tv_mode_set()`, `nv04_tv_commit()`, `nv04_tv_create()`.
- Dependencies/integration: Combines DFP disable/bind logic with TV DAC PLL selection, and delegates detection/mode/property handling to `nouveau_i2c_encoder` slave functions.
- Risks: State is split between local CRTC/RAMDAC programming and slave-encoder programming; external encoder presence is probed dynamically, so failure paths matter.
- Study notes: Compared with `tvnv17.c`, this path is simpler because the real TV timing work is pushed into the external CH7006 device.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.c`
- Purpose: Internal NV17+ TV encoder implementation, covering load detection, mode enumeration/validation, DPMS, preparation, programming, and connector properties for SDTV/HDTV component output.
- Important symbols/configuration: `nv42_tv_sample_load()`, `nv17_tv_detect()`, `nv17_tv_get_modes()`, `nv17_tv_mode_valid()`, `nv17_tv_mode_fixup()`, `nv17_tv_dpms()`, `nv17_tv_prepare()`, `nv17_tv_mode_set()`, `nv17_tv_commit()`, `nv17_tv_create_resources()`, `nv17_tv_set_property()`, `nv17_tv_create()`. Module param `nouveau_tv_norm` seeds default norm.
- Dependencies/integration: Uses `tvmodesnv17.c` norm/filter tables, DAC load sampling, DFP helpers for CTV/FP-scaler interaction, GPIO control for TVDAC pins, and standard DRM TV properties.
- Risks: Detection heuristics vary by chipset and may be unreliable; SDTV versus CTV paths diverge significantly; properties can trigger live hardware programming and modeset reprobes.
- Study notes: The key split is `TV_ENC_MODE` versus `CTV_ENC_MODE`. SDTV uses the internal TV encoder/filter path; HD/component uses a CTV path layered over flat-panel-style timing/scaling.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv04/tvnv17.h`
- Purpose: Shared state/types/helpers for the NV17 TV encoder implementation.
- Important symbols/configuration: `struct nv17_tv_state`, `enum nv17_tv_norm`, `struct nv17_tv_encoder`, `nv17_tv_norms[]`, `get_tv_norm(enc)`, inline PTV/TV-encoder read-write helpers and `nv_load_ptv`/`nv_save_ptv` macros.
- Dependencies/integration: Used by both `tvnv17.c` and `tvmodesnv17.c`; bridges high-level TV logic with PTV register access and saved state representation.
- Risks: Encodes a large state image and relies on macro-generated register names; small mistakes in these macros propagate widely.
- Study notes: This header is the contract for NV17 TV support. Read it together with `tvmodesnv17.c` to understand state layout and norm selection.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/Kbuild`
- Purpose: Build manifest for NV50+ display subsystem objects.
- Important symbols/configuration: Aggregates core display files, head/base/window/cursor/overlay channel implementations, DAC/SOR/PIOR output blocks, LUT support, and optional CRC support gated by `CONFIG_DEBUG_FS`.
- Dependencies/integration: Encodes per-generation class split through file naming (`507d`, `827d`, `907d`, `917d`, `c37d`, `c57d`, `ca7d`, etc.) and determines which display engine modules are part of `nouveau-y`.
- Risks: Wrong object composition would break class dispatch or feature availability for specific GPU generations.
- Study notes: This file shows the architectural decomposition of NV50 display: core control, per-head state, per-window channels, and per-output blocks.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/atom.h`
- Purpose: Atomic state container definitions for NV50 display heads and windows.
- Important symbols/configuration: `struct nv50_atom`, `struct nv50_head_atom`, `struct nv50_wndw_atom`, helper accessors `nv50_head_atom_get*()`, `nv50_head_atom_get_encoder()`. State includes mode timing, LUTs, dither, procamp, window images/scaling/blending, sema/notifier state, and per-block dirty masks.
- Dependencies/integration: Extends DRM atomic state structs and is consumed by NV50 head/window/base channel implementations. Includes CRC state via `crc.h`.
- Risks: Dense packed bitfields and dirty-mask bookkeeping make correctness sensitive to partial updates; many fields mirror hardware command payload formats.
- Study notes: This is the in-memory transaction model for NV50 display updates. The `set/clr` masks are as important as the payload fields.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.c`
- Purpose: Runtime class selection for the NV50 primary/base window channel implementation.
- Important symbols/configuration: `nv50_base_new()` and its `bases[]` dispatch table mapping supported display DMA classes to constructor functions (`base507c_new`, `base827c_new`, `base907c_new`, `base917c_new`).
- Dependencies/integration: Queries display object support via `nvif_mclass()` and then instantiates the appropriate generation-specific base window object.
- Risks: Capability probing is order-sensitive; unsupported class tables cause a hard failure for primary plane setup.
- Study notes: This is the generational dispatch point; the actual programming differences live in the per-class `base*` files.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base.h`
- Purpose: Declarations for NV50 base window constructors and shared helper functions.
- Important symbols/configuration: Constructors `base507c_new_`, `base507c_new`, `base827c_new`, `base907c_new`, `base917c_new`; shared ops like `base507c_acquire/release/sema_set/xlut_set`, and exported `base507c_format[]`, `base907c`.
- Dependencies/integration: Pulled by generation-specific base window implementations and generic `base.c`.
- Risks: Minimal by itself; the important part is that it exposes shared helpers across class variants, so signature drift would ripple broadly.
- Study notes: Use this as the map of what functionality is reused versus specialized across base window classes.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base507c.c`
- Purpose: Base/primary window implementation for NV50-class `507c` display channels, including pushbuffer emission for image, LUT, notifier, semaphore, and update operations.
- Important symbols/configuration: `base507c_update()`, `base507c_image_set/clr()`, `base507c_xlut_set/clr()`, `base507c_ntfy_*()`, `base507c_sema_*()`, `base507c_acquire()/release()`, `base507c_new_()`, `base507c_new()`, `base507c_format[]`, and the `base507c` function table.
- Dependencies/integration: Uses `nvif_push507c` macros, NV507C class method definitions, DRM atomic plane checks, `nv50_wndw_new_()`, and notifier memory layout macros.
- Risks: Pushbuffer programming is low-level and class-specific; one suspicious line duplicates `PITCH` field assignment in `SURFACE_SET_STORAGE`, so readers should verify whether this is intended or macro misuse.
- Study notes: This file defines the baseline semantics reused by later classes: plane-state validation, buffer binding, semaphores/notifiers, and core-LUT linkage.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base827c.c`
- Purpose: `827c`-class base window variant that mostly reuses `507c` behavior but overrides image programming for the newer class layout.
- Important symbols/configuration: `base827c_image_set()`, `base827c` function table, `base827c_new()`.
- Dependencies/integration: Reuses almost all shared helpers from `base507c.c`; only `image_set` changes to emit NV827C methods (`SET_CONTEXT_DMAS_ISO`, dual offsets, storage layout).
- Risks: Same command-stream fragility as `507c`; reuse means bugs in shared helper paths affect this class too.
- Study notes: Best read as a delta against `base507c.c`, not as a standalone design.

## `sources/bpf-next/drivers/gpu/drm/nouveau/dispnv50/base907c.c`
- Purpose: `907c`-class base window variant adding richer input-LUT and CSC support on top of the shared base-window model.
- Important symbols/configuration: `base907c_image_set()`, `base907c_xlut_set/clr()`, `base907c_ilut()`, `base907c_csc()`, `base907c_csc_set/clr()`, `csc_drm_to_base()`, exported function table `base907c`, and `base907c_new()`.
- Dependencies/integration: Uses NV907C class methods, `head907d_olut_load` callback for ILUT data, DRM CTM (`drm_color_ctm`) conversion, and shared notifier/semaphore/update helpers from `507c`.
- Risks: CSC conversion clamps to hardware limits and drops constant offsets because DRM CTM lacks them; color pipeline behavior depends on precise format/LUT programming and could regress subtly.
- Study notes: The main advancement over older classes is color management. Focus on how DRM color abstractions are translated into NV907C base-window CSC/LUT programming.
