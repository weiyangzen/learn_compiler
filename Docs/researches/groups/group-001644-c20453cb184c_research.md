## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.c`
- Purpose: low-level Hibmc DP hardware bring-up, mode programming, link/display enablement, HPD handling, and built-in colorbar control.
- Important symbols/config: `hibmc_dp_set_tu()` computes TU integer/fraction from mode clock, `HIBMC_DP_BPP`, lane count, and link rate; `hibmc_dp_set_sst()`/`hibmc_dp_link_cfg()` program stream/timing/MSA registers; `hibmc_dp_hw_init()` sets default caps to 2 lanes at `DP_LINK_BW_8_1`, resets blocks, enables clocks/HDCP defaults.
- Dependencies: Linux MMIO/poll/delay APIs, DRM mode flags/logging, register helpers from `dp_reg.h`/`dp_comm.h`, SERDES/link/AUX helpers (`hibmc_dp_serdes_init()`, `hibmc_dp_link_training()`, `hibmc_dp_aux_init()`).
- Integration role: called from `hibmc_drm_dp.c` encoder/connector flow; owns DP-side state transitions before CRTC scanout is enabled.
- Risks/study notes: hard-coded default link caps may exceed sink or board capability until training corrects them; TU/SST math uses magic constants/rounding and spread-spectrum compensation, so precision/overflow assumptions deserve validation; colorbar path indexes `g_rgb_raw` directly from user-controlled pattern after debugfs validation.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_hw.h`
- Purpose: public DP hardware API and top-level DP object definitions for the Hibmc DRM driver.
- Important symbols/config: `struct hibmc_dp` embeds DRM encoder/connector/AUX plus `dp_dev`, MMIO base, debug colorbar config, IRQ status; enums define HPD state and colorbar patterns.
- Dependencies: DRM core types, DP helper headers, opaque `struct hibmc_dp_dev` defined elsewhere.
- Integration role: shared contract between DP implementation files and the main Hibmc DRM driver.
- Risks/study notes: header exposes only the outer DP wrapper; most link/AUX/SERDES state is hidden in `hibmc_dp_dev`, so understanding training/HPD requires companion files.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_link.c`
- Purpose: executes DP link training, sink capability discovery, training pattern programming, and downgrade fallback.
- Important symbols/config: `hibmc_dp_get_serdes_rate_cfg()` maps DP bandwidth codes to SERDES encodings; CR and EQ phases are split across `hibmc_dp_link_training_cr_pre()`, `_cr()`, `_channel_eq()`; downgrade policy reduces rate first for CR failure, prefers lane reduction after CR-only success but EQ failure.
- Dependencies: DRM DP DPCD/link-status helpers, SERDES helpers, register field writes to PHY/video control, `dp->dpcd`, `dp->link.train_set`, and AUX channel access.
- Integration role: invoked from `hibmc_dp_mode_set()` before mode programming if channel EQ is not already complete.
- Risks/study notes: many failure paths return `0` with status bits cleared instead of hard errors, so outer retry logic depends on state flags; lane reduction uses `dp->link.cap.lanes--`, assuming only 2->1 transitions; pattern disable on error is best-effort, return value ignored.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_reg.h`
- Purpose: register offsets and bitfield definitions for the Hibmc DP block and associated SERDES host block.
- Important symbols/config: AUX/HPD/PHY/video/timing/interrupt registers; SERDES offsets and fixed TX de-emphasis values; `HIBMC_DP_INTSTAT`/`HIBMC_DP_INTCLR` are absolute MMIO offsets outside the local DP base window.
- Dependencies: Linux bitfield macros like `BIT()`/`GENMASK()`.
- Integration role: canonical hardware interface layer used by all Hibmc DP source files.
- Risks/study notes: mixed local offsets and large absolute offsets make base arithmetic important; several symbolic constants encode hardware policy values rather than pure layout.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_serdes.c`
- Purpose: configures DP SERDES TX voltage/pre-emphasis and switches SERDES link rate.
- Important symbols/config: `serdes_tx_cfg[4][4]` maps DP training levels to PMA de-emphasis words; `hibmc_dp_serdes_rate_switch()` writes both lane rate registers and waits for `DP_SERDES_DONE`; init seeds both lanes with `VOL0/PRE0` and defaults to 8.1 Gbps encoding.
- Dependencies: `FIELD_GET`/`FIELD_PREP`, SERDES register definitions from `dp_reg.h`, link-rate scale constant from `dp_config.h`.
- Integration role: physical-layer backend for link training and hardware initialization.
- Risks/study notes: ragged initializer leaves unsupported voltage/pre-emphasis combinations as zero and returns `-EINVAL`; only two lanes are explicitly written; success is determined by a single shared lane-status register.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_de.c`
- Purpose: implements the basic display engine/CRTC/primary-plane path for Hibmc non-DP scanout programming.
- Important symbols/config: fixed PLL table keyed by `hdisplay`/`vdisplay`; plane check forbids scaling, negative positions, and non-128-byte-aligned stride; mode validation also hard-restricts refresh to ~60 Hz and table-listed resolutions.
- Dependencies: DRM atomic helpers, GEM VRAM helper, Hibmc register macros, power/current gate helpers from `hibmc_drm_drv.c`.
- Integration role: creates the sole CRTC and primary plane used by both VGA and DP encoders; programs CRT timing, framebuffer base/stride, DPMS, gamma LUT, and vblank IRQ mask.
- Risks/study notes: PLL selection ignores exact pixel clock beyond resolution table; `format_pll_reg()` builds a register from zeroed PLL fields and appears to rely on later `display_ctrl_adjust()` writes for actual clocking; stride and visible-region checks are strict and may reject otherwise valid fb layouts.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_debugfs.c`
- Purpose: exposes a debugfs write-only control and readback path for DP colorbar configuration.
- Important symbols/config: `colorbar-cfg` accepts four space-separated values mapped into `struct hibmc_dp_cbar_cfg`; bounds-checks `enable`, `self_timing`, and `pattern`.
- Dependencies: debugfs/seq_file, DRM device enter/exit guards, `hibmc_dp_set_cbar()`.
- Integration role: developer/operator hook to exercise the DP test-pattern path without full userspace modesetting changes.
- Risks/study notes: comments invert enable semantics (“0 enable, 1 disable”) while code treats `cfg->enable` as direct boolean; parser uses a 12-byte input buffer, so longer but otherwise valid strings are rejected.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_dp.c`
- Purpose: DRM connector/encoder glue for the Hibmc DP output, including mode validation, hotplug detection, AUX registration, and HPD threaded IRQ handling.
- Important symbols/config: connector mode fetches EDID through `drm_edid_read()`, detect path optionally uses cached HPD IRQ state plus DPCD/branch sink-count queries, mode validation compares `mode->clock * BPP` against current trained link budget.
- Dependencies: Hibmc DP hardware API, DRM probe/atomic helpers, DP capability helpers, `dp_comm.h`/`dp_config.h`.
- Integration role: bridges generic DRM object lifecycle to DP hardware/link code; invoked from `hibmc_kms_init()` when DP hardware is present.
- Risks/study notes: `drmm_encoder_init(..., NULL, DRM_MODE_ENCODER_TMDS, ...)` leaves encoder funcs to helper callbacks only; `mode_valid` uses current negotiated caps, so validation before training may reflect defaults rather than sink limits; HPD ISR branches solely on `irq_status & BIT(2)`.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.c`
- Purpose: top-level PCI DRM driver for Hibmc, including MMIO mapping, power/reset sequencing, KMS assembly, VRAM helper setup, and MSI interrupt registration.
- Important symbols/config: two-vector MSI model (`hibmc-vblank`, `hibmc-hpd`); DP support is runtime-detected by reading `HIBMC_DP_HOST_SERDES_CTRL`; dumb buffers are created with 128-byte pitch alignment via VRAM helper.
- Dependencies: PCI, DRM core/helpers, Hibmc DE/VDAC/DP subsystems, DP interrupt registers, power/current-gate helpers.
- Integration role: central entrypoint that wires DE, optional DP, and VGA DAC into one DRM device and registers it with userspace.
- Risks/study notes: DP presence detection is heuristic (`readl()` nonzero); threaded IRQ setup depends on vector ordering from `pci_alloc_irq_vectors()`; teardown uses generic atomic shutdown and does not show subsystem-specific cleanup beyond managed resources.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_drv.h`
- Purpose: shared Hibmc DRM private structures, object conversion helpers, and cross-file function declarations.
- Important symbols/config: `struct hibmc_drm_private` contains MMIO base, DRM device, primary plane, single CRTC, VGA DAC state, and DP state; `HIBMC_MIN_VECTORS/HIBMC_MAX_VECTORS` define IRQ expectations.
- Dependencies: I2C bit-banging types, DRM framebuffer/core types, DP API header.
- Integration role: common driver-local ABI for Hibmc subsystems.
- Risks/study notes: object layout implies a single display pipeline with multiple encoders rather than independent CRTCs.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_i2c.c`
- Purpose: software DDC/I2C implementation over Hibmc GPIO registers for the VGA DAC path.
- Important symbols/config: open-drain behavior is emulated by toggling GPIO direction; `hibmc_ddc_create()` installs `i2c-algo-bit` callbacks with 20 µs bit delay and 2 ms timeout.
- Dependencies: DRM device parentage, PCI/MMIO access through `hibmc_drm_private`, Linux `i2c-algo-bit`.
- Integration role: provides the adapter consumed by `hibmc_drm_vdac.c` for EDID probing.
- Risks/study notes: GPIO register offsets are hard-coded locally, not in the main register header; signal sampling mutates direction registers, which may have side effects if shared.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_regs.h`
- Purpose: register/bitfield definitions for the Hibmc display engine, power management, interrupts, PLLs, and CRT timing blocks.
- Important symbols/config: `HIBMC_FIELD(field, value)` helper packs values with corresponding `_MASK`; includes fixed PLL programming words for common pixel clocks.
- Dependencies: basic shift/mask macros only.
- Integration role: hardware contract for DE, VGA DAC enable, vblank control, and power/current gate programming.
- Risks/study notes: register set mixes generic bitfield builders with precomputed PLL magic values; understanding clock behavior needs both these constants and the programming sequence in `hibmc_drm_de.c`.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/hibmc_drm_vdac.c`
- Purpose: DRM connector/encoder setup for Hibmc analog VGA output with DDC-based mode discovery.
- Important symbols/config: EDID path falls back to `drm_add_modes_noedid()` and prefers 1024x768; encoder `mode_set` simply enables panel-output control bits in `HIBMC_DISPLAY_CONTROL_HISILE`.
- Dependencies: I2C/DDC helper from `hibmc_drm_i2c.c`, DRM connector/encoder helpers, Hibmc register definitions.
- Integration role: second output path beside DP, attached to the single Hibmc CRTC.
- Risks/study notes: no hotplug GPIO/IRQ logic, only polling; output enable is coarse and does not appear to manage disable sequencing explicitly beyond connector teardown.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Kconfig`
- Purpose: Kconfig entry for Hisilicon Kirin DRM support.
- Important symbols/config: `CONFIG_DRM_HISI_KIRIN` depends on DRM, OF, and ARM64 or COMPILE_TEST; selects KMS helper, GEM DMA helper, client selection, and MIPI DSI.
- Dependencies: kernel Kconfig symbols only.
- Integration role: enables the `kirin-drm` and `dw_drm_dsi` objects built in the sibling Makefile.
- Risks/study notes: help text targets hi6220 specifically despite broader “Kirin series” wording.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/Makefile`
- Purpose: build manifest for Kirin DRM.
- Important symbols/config: `kirin-drm-y := kirin_drm_drv.o kirin_drm_ade.o`; `obj-$(CONFIG_DRM_HISI_KIRIN)` also adds `dw_drm_dsi.o`.
- Dependencies: `CONFIG_DRM_HISI_KIRIN`.
- Integration role: shows architecture split between DRM master/ADE display engine and a separate DesignWare DSI host component.
- Risks/study notes: DSI object is built under the same config but is componentized at runtime, not linked into `kirin-drm.o` directly.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_drm_dsi.c`
- Purpose: DesignWare MIPI DSI host driver for Hi6220/Kirin, handling PHY timing, PLL parameter derivation, encoder hooks, DSI host registration, and bridge attachment.
- Important symbols/config: `dsi_calc_phy_rate()` and `dsi_get_phy_params()` derive PLL/timing values from requested lane rate; `dsi_set_mipi_phy()` programs PHY test interface registers; encoder validation checks a specific common-denominator relation between adjusted pixel clock and lane byte clock.
- Dependencies: clocks, platform resources, component framework, DRM encoder/bridge helpers, MIPI DSI host API, register helpers from `dw_dsi_reg.h`.
- Integration role: downstream output component bound by the Kirin DRM master; bridges the ADE CRTC to an external panel/bridge attached to DSI port 1.
- Risks/study notes: only RGB888 is really handled; validation heuristic `mode->clock/dsi->lanes == lane_byte_clk_kHz/3` is narrow and worth scrutiny; many PHY calculations use chip-specific constants with no bounds checking beyond frequency table search.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/dw_dsi_reg.h`
- Purpose: register map and bit helpers for the DesignWare DSI host/PHY block.
- Important symbols/config: core power/reset, PHY test interface, video timing registers, video mode enums, and `dw_update_bits()` helper.
- Dependencies: MMIO read/write and bit macros.
- Integration role: single register definition source for `dw_drm_dsi.c`.
- Risks/study notes: `MASK(x)` is local and assumes `x > 0`; test interface register indices are chip-specific magic values rather than self-describing fields.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_ade_reg.h`
- Purpose: register/bitfield definitions for the Kirin ADE display engine, overlay/compositor, RDMA/clip/ctrans blocks, LDI output, and media-bus QoS.
- Important symbols/config: address generators for channel/overlay/ctrans/clip blocks; enums for framebuffer formats, channel IDs, overlays, alpha modes, LDI output/work modes, and QoS modes; `ade_update_bits()` helper.
- Dependencies: MMIO access and `BIT_ULL`/`MASK` macros.
- Integration role: hardware contract for the ADE CRTC/plane implementation.
- Risks/study notes: many offsets encode pipeline topology assumptions; understanding channel programming requires following offset enums like `RDMA_OFST`, `CLIP_OFST`, `OVLY_OFST`, `CTRAN_OFST`.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_ade.c`
- Purpose: ADE-based CRTC/plane implementation for Kirin/Hi6220, covering power, clocks, mode setup, overlay routing, DMA scanout, clipping, and vblank IRQ.
- Important symbols/config: `ade_driver_data` exports the driver profile used by the master driver; only primary-plane path is implemented (`ADE_CH_NUM` says one channel used here); mode fixup rounds the pixel clock through `clk_round_rate()`.
- Dependencies: clocks/reset/regmap/syscon, DRM DMA framebuffer helpers, ADE register header, Kirin driver-private types.
- Integration role: hardware-specific display-controller backend plugged into the generic Kirin DRM master via `kirin_drm_data`.
- Risks/study notes: scaling/ctrans for overlay planes are TODOs; `config_max_height` bug is elsewhere but this file advertises 2048x2048 capability; several power-up callers ignore errors; debug dumping is compiled in with `ADE_DEBUG 1`.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.c`
- Purpose: generic Kirin DRM master driver that allocates the DRM device, initializes planes/CRTC via `kirin_drm_data`, binds component outputs, and manages KMS lifecycle.
- Important symbols/config: `kirin_drm_private` stores one CRTC, up to two planes, and opaque hardware context; `kirin_drm_private_init()` delegates almost all hardware specifics through function pointers in `struct kirin_drm_data`.
- Dependencies: component framework, OF graph helpers, DRM core/atomic/vblank/helpers, hardware profile from `ade_driver_data`.
- Integration role: reusable framework for Kirin display controllers plus external components like DSI.
- Risks/study notes: `max_height` is set from `config_max_width`, likely a typo; `crtc->port` assignment stores a node after `of_node_put(port)`, which merits careful ownership review.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/kirin/kirin_drm_drv.h`
- Purpose: common private structs and hardware-profile interface for the Kirin DRM stack.
- Important symbols/config: `struct kirin_drm_data` bundles supported formats, plane counts, DRM ops tables, and HW context alloc/cleanup hooks; container macros wrap embedded DRM objects.
- Dependencies: DRM and platform-device types from included context.
- Integration role: abstraction boundary between the generic Kirin master driver and the ADE-specific implementation.
- Risks/study notes: opaque `void *hw_ctx` keeps coupling low but pushes type safety into per-backend files.

## `sources/bpf-next/drivers/gpu/drm/hyperv/Kconfig`
- Purpose: Kconfig entry for the Hyper-V synthetic video DRM driver.
- Important symbols/config: `CONFIG_DRM_HYPERV` depends on DRM, PCI, and `HYPERV_VMBUS`; selects GEM shmem helper and KMS helper.
- Dependencies: kernel Kconfig only.
- Integration role: enables build of `hyperv_drm.o`.
- Risks/study notes: help explicitly recommends disabling the older framebuffer driver to make DRM the default.

## `sources/bpf-next/drivers/gpu/drm/hyperv/Makefile`
- Purpose: build manifest for Hyper-V DRM.
- Important symbols/config: final module is composed of driver, modeset, and VMBus protocol objects.
- Dependencies: `CONFIG_DRM_HYPERV`.
- Integration role: documents the three-way split between bus/bootstrap, KMS, and protocol transport.
- Risks/study notes: none beyond straightforward object composition.

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm.h`
- Purpose: shared Hyper-V DRM device structure and cross-file function declarations.
- Important symbols/config: `struct hyperv_drm_device` embeds all DRM objects, screen/VRAM capability state, VMBus protocol buffers, protocol version, and host device pointer; `VMBUS_MAX_PACKET_SIZE` fixes both init/recv buffer size.
- Dependencies: DRM core types and Hyper-V device type.
- Integration role: private ABI joining driver bootstrap, modeset, and protocol code.
- Risks/study notes: `init_buf` and `recv_buf` are reused for synchronous protocol exchanges, so protocol sequencing matters.

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_drv.c`
- Purpose: Hyper-V driver bootstrap across both PCI stub probing and real VMBus device probing, including VRAM allocation/mapping and suspend/resume.
- Important symbols/config: PCI driver is effectively a Gen1 compatibility stub; main path is `hyperv_vmbus_probe()` which connects to VSP, allocates MMIO VRAM, updates VRAM GPA, initializes KMS, and registers DRM.
- Dependencies: Hyper-V VMBus APIs, aperture helpers, DRM shmem/fbdev helpers, local protocol/modeset modules.
- Integration role: central lifecycle manager for the synthetic video device.
- Risks/study notes: failing to update VRAM location is downgraded to warning; suspend closes VMBus after DRM suspend, resume reconnects and re-advertises VRAM; cleanup assumes `hv_get_drvdata()` returns a DRM device pointer.

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_modeset.c`
- Purpose: simple KMS implementation for Hyper-V using a single shadow-backed primary plane, one CRTC, one connector, and dirty-rectangle propagation into VRAM/VSP.
- Important symbols/config: only `DRM_FORMAT_XRGB8888` is supported; `hyperv_plane_atomic_update()` iterates damage clips, blits changed regions into cacheable VRAM, and sends `SYNTHVID_DIRT`; connector exposes virtual modes capped by host-advertised maxima.
- Dependencies: DRM atomic/shadow-plane/damage/panic/vblank helpers, Hyper-V protocol functions, shared VRAM pointer in `hyperv_drm_device`.
- Integration role: userspace-visible display model layered atop the synthetic video transport.
- Risks/study notes: no scaling/rotation/modifier flexibility beyond linear XRGB8888; enable path assumes `plane_state->fb` exists when CRTC is enabled; dirty updates are ignored if host says `dirt_needed == false`.

## `sources/bpf-next/drivers/gpu/drm/hyperv/hyperv_drm_proto.c`
- Purpose: implements the Hyper-V synthetic video protocol over VMBus: version negotiation, VRAM advertisement, situation updates, cursor suppression, dirty-rect signaling, resolution discovery, and receive-path event handling.
- Important symbols/config: packed message structs mirror wire protocol; version negotiation prefers Win10 (`3.5`) then Win8 (`3.2`); supported-resolution query populates max/preferred mode limits when available.
- Dependencies: Hyper-V channel send/recv/open/close APIs, DRM logging, shared buffers/completion from `hyperv_drm_device`.
- Integration role: transport/control plane used by the DRM driver and KMS code.
- Risks/study notes: synchronous waits use a shared completion and shared init buffer, so overlapping requests would be unsafe; `hyperv_receive_sub()` copies full packet-sized buffers regardless of actual message size; cursor hiding is a host-compatibility workaround, not an optional feature.

## `sources/bpf-next/drivers/gpu/drm/i915/Kconfig`
- Purpose: main Kconfig for Intel i915, declaring dependencies, selected helper subsystems, debug/profile menus, and optional features like GVT, PXP, and DP tunnel.
- Important symbols/config: strong dependency set on x86/PCI/non-RT; `DRM_I915_FORCE_PROBE` configures default force-probe module parameter; debug options are split into `Kconfig.debug` and `Kconfig.profile`.
- Dependencies: broad kernel graphics, ACPI, memory-management, sync, TTM, and auxiliary-bus subsystems.
- Integration role: compile-time feature matrix for a large monolithic DRM driver.
- Risks/study notes: many selects pull in significant infrastructure; force-probe can taint the kernel and intentionally override normal PCI support gating.

## `sources/bpf-next/drivers/gpu/drm/i915/Kconfig.debug`
- Purpose: developer/debug-focused Kconfig for i915 diagnostics, selftests, verbose tracing, and stricter build behavior.
- Important symbols/config: `DRM_I915_DEBUG` fans out into many subordinate debug features; `DRM_I915_WERROR` adds `-Werror`; selftests can run at module load with `i915.selftest`.
- Dependencies: mostly gated by `EXPERT`, sometimes `!COMPILE_TEST`, and select debug/test subsystems like `DEBUG_FS`, `STACKTRACE`, `FAULT_INJECTION`, `SW_SYNC`.
- Integration role: toggles build-time and runtime instrumentation for development and CI.
- Risks/study notes: several options explicitly warn about performance impact, fatal BUGs, or dangerous hardware-side effects.

## `sources/bpf-next/drivers/gpu/drm/i915/Makefile`
- Purpose: massive build manifest for i915, defining compiler flags, object groupings, feature-conditional source inclusion, and header/kernel-doc test machinery.
- Important symbols/config: `subdir-ccflags-y += -DI915` supports display code sharing; object groups are organized into core, GT, GEM, display, GuC/GSC, PXP, selftests, and GVT; `CONFIG_DRM_I915_WERROR` also enables generated header tests.
- Dependencies: many Kconfig conditionals such as `CONFIG_DEBUG_FS`, `CONFIG_ACPI`, `CONFIG_HWMON`, `CONFIG_DRM_I915_DP_TUNNEL`, `CONFIG_DRM_I915_SELFTEST`.
- Integration role: authoritative map of i915 subsystem composition and optional feature boundaries.
- Risks/study notes: sorted lists are explicitly required; header-test generation shells out to `find`, so additions/removals affect CI-like behavior when WERROR is enabled.

## `sources/bpf-next/drivers/gpu/drm/i915/display/bxt_dpio_phy_regs.h`
- Purpose: register definitions for Intel Broxton DPIO PHY/PLL/common-lane/PCS/TX blocks.
- Important symbols/config: address-selection macros (`BXT_PHY_BASE`, `_BXT_PHY_CH`, lane offsets) abstract per-PHY/per-channel register layout; numerous `REG_FIELD_PREP` masks model PLL divisors, calibration, swing/de-emphasis, and power controls.
- Dependencies: `intel_display_reg_defs.h` MMIO/register helper macros.
- Integration role: low-level hardware description used by Broxton display PHY programming code elsewhere in i915.
- Risks/study notes: macros encode nontrivial topology assumptions about PHY/channel/lane mapping; misuse of `_PICK_EVEN_2RANGES`/`_PIPE` inputs would target wrong MMIO addresses.

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ch7017.c`
- Purpose: i915 DVO driver for Chrontel CH7017/7018/7019 LVDS/TV encoder chips over I2C.
- Important symbols/config: chip detect reads `CH7017_DEVICE_ID`; mode set programs LVDS PLL, output channel selection, active-pixel/line registers, and power-down bits based on pixel clock and assumed dual-channel high-clock policy.
- Dependencies: `intel_dvo_device` abstraction, I2C transfers, DRM debug logging.
- Integration role: one concrete backend in the legacy DVO encoder framework.
- Risks/study notes: TV/VGA outputs are explicitly powered down and unsupported; dual-channel detection is hardcoded as “assume yes for now” in one path; detect always reports connected after init succeeds.

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ch7xxx.c`
- Purpose: i915 DVO driver for Chrontel CH7xxx DVI transmitters.
- Important symbols/config: detects vendor/device IDs through `CH7xxx_REG_VID/DID`; `detect()` toggles power state to sample `CH7xxx_CONNECTION_DETECT`; `mode_set()` chooses timing/filter values based on whether clock is <= 65 MHz and sets sync polarity.
- Dependencies: I2C transfers, DVO framework types, DRM logging.
- Integration role: legacy external DVI transmitter support within i915’s DVO subsystem.
- Risks/study notes: only coarse clock buckets are used for analog tuning registers; connection detect mutates PM state temporarily; quiet flag suppresses probe-time I2C noise.

## `sources/bpf-next/drivers/gpu/drm/i915/display/dvo_ivch.c`
- Purpose: i915 DVO driver for the Intel 82807AA IVCH LVDS bridge/panel fitter.
- Important symbols/config: 16-bit register access over a special I2C transaction pattern; backup register list is saved at probe for resume-time restoration; `mode_set()` enables panel fitting and computes scaling ratios when requested mode differs from adjusted panel mode.
- Dependencies: DVO framework, I2C messaging, DRM debug logging.
- Integration role: legacy LVDS bridge support with its own DPMS/reset sequencing.
- Risks/study notes: detection relies on the device responding at an address matching `VR00_BASE_ADDRESS_MASK`; `detect()` always returns connected after init; resume robustness depends on the backup list being complete.
