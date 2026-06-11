## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_reg.h`
- Purpose: central MMIO register/bitfield map for gma500 Intel display blocks: GPIO/GMBUS, panel power, PFIT, DPLL, SDVO/LVDS/MIPI/DP, pipe stats, planes, cursors, sideband/DPIO, and interrupt-related display registers.
- Important symbols: `GMBUS*`, `PP_*`, `PFIT_*`, `DPLL_*`, `SDVO_*`, `PIPE*STAT`, `PIPE*CONF`, `PORT_HOTPLUG_*`, `DP*_AUX_CH_*`, MIPI DCS command values, and helper macros `PSB_MASK`, `SET_FIELD`, `GET_FIELD`, `_PIPE`.
- Dependencies/integration: consumed by driver code that performs raw register reads/writes (`psb_intel_sdvo.c`, `psb_irq.c`), so this header is effectively the hardware ABI for Poulsbo/Oaktrail/Cedartrail/MRST display programming.
- Risks: mixed platform generations share names but not always semantics; several fields require preserve masks before writes; many magic bit encodings and aliases make accidental misuse easy; typo-like names such as `PIPE_VSYNC_ENABL` are part of the source interface and must be handled carefully.
- Study notes: read it by subsystem rather than top-to-bottom; keep track of which blocks are SDVO-era versus MRST/MIPI versus Cedarview sideband/DP.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo.c`
- Purpose: SDVO encoder/connector implementation for gma500 DRM, covering SDVO command transport over I2C, mode setup, detect/get_modes, DPMS, TV/LVDS enhancement properties, and DDC proxying.
- Important symbols: `struct psb_intel_sdvo`, `struct psb_intel_sdvo_connector`, `psb_intel_sdvo_write_cmd()`, `psb_intel_sdvo_read_response()`, DTD conversion helpers, `psb_intel_sdvo_mode_fixup()/mode_set()`, `psb_intel_sdvo_detect()`, `psb_intel_sdvo_set_property()`, and init helpers for DVI/TV/VGA/LVDS outputs.
- Dependencies: Linux I2C, DRM connector/encoder helpers, EDID helpers, `psb_intel_reg.h` for MMIO bits, and `psb_intel_sdvo_regs.h` for protocol structures/opcodes. It also depends on gma/psb private helpers and BIOS-derived SDVO mappings.
- Integration role: bridges kernel DRM state to the external SDVO device protocol and then to SDVOB/SDVOC register programming; exposes legacy TV/LVDS tuning as DRM properties and uses a proxy I2C adapter to reach per-output DDC.
- Risks: command/reply handling is timing-sensitive and assumes specific packed layouts; output detection mixes EDID probing, SDVO attached-display bitmasks, and analog fallback hacks; some HDMI paths are stubbed or incomplete (`set_avi_infoframe()` always fails); property changes trigger full modesets.
- Study notes: follow the flow `init -> caps/output setup -> detect/get_modes -> mode_fixup -> mode_set -> dpms`; the DTD conversion helpers are the key translation layer between DRM modes and SDVO protocol timing blocks.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_intel_sdvo_regs.h`
- Purpose: SDVO protocol definition header: output bitmasks, packed command/response structures, I2C register addresses, command opcodes, enhancement enums, HDMI/TV/LVDS protocol constants.
- Important symbols: `struct psb_intel_sdvo_caps`, `struct psb_intel_sdvo_dtd`, `SDVO_I2C_*`, `SDVO_CMD_*`, `struct psb_intel_sdvo_tv_format`, `struct psb_intel_sdvo_enhancements_reply`, HDMI encode/colorimetry constants, and `SDVO_NEED_TO_STALL`.
- Dependencies/integration: directly paired with `psb_intel_sdvo.c`; packed structs and bitfields define the wire format exchanged with the SDVO device over I2C, so structure size checks in the C file rely on this header.
- Risks: heavy use of packed bitfields makes layout/compiler assumptions critical; some comments/names carry old Intel naming and typos (`SDVO_DTD_SDVO_FLAS`), so semantic intent must be verified against actual usage.
- Study notes: treat this as the SDVO “firmware protocol” companion to the MMIO register header; compare command IDs here with the debug command table in `psb_intel_sdvo.c`.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.c`
- Purpose: interrupt management for gma500 display and SGX blocks, including install/uninstall, pipe vblank enable/disable, top-half IRQ dispatch, pipestat handling, and frame counter reads.
- Important symbols: `gma_enable_pipestat()`, `gma_disable_pipestat()`, `gma_pipe_event_handler()`, `gma_irq_handler()`, `gma_irq_preinstall()/postinstall()`, `gma_crtc_enable_vblank()`, `gma_crtc_get_vblank_counter()`.
- Dependencies: DRM vblank/event APIs, psb power gating helpers, `psb_intel_reg.h` for pipe/status register offsets and bits, and `psb_reg.h` for SGX/VDC interrupt registers.
- Integration role: connects hardware interrupt status to DRM core vblank/page-flip delivery, hotplug callback dispatch, and SGX fault reporting; also coordinates with runtime display power access before touching some registers.
- Risks: pipestat clearing is intentionally retry-heavy because bits are “sticky”; vblank support is effectively wired for pipes A/B in several places even though helpers accept pipe 2; SGX fault logging is verbose but recovery is minimal.
- Study notes: distinguish VDC top-level mask bits from per-pipe `PIPE*STAT` second-level bits; the vblank counter reader shows how unsynchronized high/low frame registers are stabilized.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_irq.h`
- Purpose: public prototypes for gma500 IRQ/vblank helpers.
- Important symbols: install/uninstall hooks, vblank enable/disable/counter accessors, and pipestat toggles.
- Dependencies/integration: small interface layer consumed by other gma500 driver code; leaks `struct drm_psb_private` in function signatures without including its definition here.
- Risks: minimal on its own; correctness depends entirely on matching implementation semantics in `psb_irq.c`.
- Study notes: useful as the concise API surface for the interrupt subsystem.

## `sources/bpf-next/drivers/gpu/drm/gma500/psb_reg.h`
- Purpose: register/bitfield definitions for non-display PSB blocks, mainly SGX/2D engine/BIF/power-management registers.
- Important symbols: SGX event/status registers (`PSB_CR_EVENT_*`), BIF fault bits, 2D command block encodings (`PSB_2D_*`), clock gating, reset bits, and power-management constants.
- Dependencies/integration: used by interrupt handling and likely rendering/memory-management code elsewhere; in the provided subset it directly supports SGX fault handling and interrupt masking in `psb_irq.c`.
- Risks: raw hardware packet/register definitions are easy to misuse; many masks rely on paired `*_SHIFT` and `*_CLRMASK` conventions rather than type-safe helpers.
- Study notes: split mentally into SGX control, BIF/MMU fault reporting, 2D blit packet layout, and power-management constants.

## `sources/bpf-next/drivers/gpu/drm/gud/Kconfig`
- Purpose: Kconfig entry for the Generic USB Display DRM driver.
- Important symbols/configuration: `config DRM_GUD`, `depends on DRM && USB && MMU`, and selected helpers `LZ4_COMPRESS`, `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_GEM_SHMEM_HELPER`, `BACKLIGHT_CLASS_DEVICE`.
- Dependencies/integration: declares that GUD is a DRM USB display stack with shmem-backed GEM and optional compression/backlight support.
- Risks: MMU dependency is explicit, so the driver is unavailable on configs without it; helper selections imply a fairly full DRM stack.
- Study notes: this is the configuration root for the `gud.o` composite module.

## `sources/bpf-next/drivers/gpu/drm/gud/Makefile`
- Purpose: build composition for the GUD driver.
- Important symbols/configuration: `gud-y := gud_drv.o gud_pipe.o gud_connector.o` and `obj-$(CONFIG_DRM_GUD) += gud.o`.
- Dependencies/integration: shows a tight split between device/probe core, pipe/flush path, and connector/property handling.
- Risks: none by itself; changes in object ordering can matter only if there are init-time link dependencies.
- Study notes: useful roadmap for the GUD source layout.

## `sources/bpf-next/drivers/gpu/drm/gud/gud_connector.c`
- Purpose: connector-side implementation for GUD USB displays: detect, EDID/mode enumeration, TV/backlight property modeling, state reset, and connector/encoder object creation.
- Important symbols: `struct gud_connector`, backlight worker path, `gud_connector_detect()`, `gud_connector_get_modes()`, `gud_connector_add_properties()`, `gud_connector_fill_properties()`, and `gud_get_connectors()`.
- Dependencies: DRM atomic/connector/EDID/property helpers, Linux backlight and workqueues, GUD protocol requests via `gud_usb_get()/set()`, and UAPI constants from `<drm/gud.h>`.
- Integration role: maps device-advertised connector descriptors and property lists into DRM connector objects, while translating DRM TV/backlight state back into protocol property arrays for state validation/commit.
- Risks: EDID handling distinguishes “override” versus fallback mode lists in a subtle way; property support is protocol-driven and silently ignores unknown future properties; backlight updates require worker indirection to avoid lock ordering problems.
- Study notes: the most important local abstraction is that connector TV state doubles as the container for USB gadget properties, including backlight brightness.

## `sources/bpf-next/drivers/gpu/drm/gud/gud_drv.c`
- Purpose: main GUD USB DRM driver: USB control transport, descriptor/status handling, mode-config and format setup, buffer allocation, debugfs stats, and probe/disconnect/suspend/resume entry points.
- Important symbols: `gud_usb_control_msg()`, `gud_usb_transfer()`, `gud_usb_get()/set()`, `gud_get_display_descriptor()`, `gud_plane_add_properties()`, `gud_probe()`, and `gud_drm_driver`.
- Dependencies: USB core, DRM atomic/GEM/shmem/fbdev helpers, LZ4, scatter-gather DMA, and GUD protocol structures/constants. It delegates connector creation to `gud_get_connectors()` and plane flushing to `gud_pipe.c`.
- Integration role: owns device lifetime and protocol transport, chooses supported DRM formats from device-advertised pixel formats, allocates bulk/compression buffers, and registers the single-plane/single-CRTC pipeline.
- Risks: protocol robustness depends on optional status polling after control transfers; a misbehaving device can still drive large allocations up to the capped 64 MiB bulk buffer; XRGB8888 emulation depends on fallback conversion support.
- Study notes: read `gud_probe()` as the initialization script; transport helpers intentionally duplicate small buffers off-stack for safe USB control messaging.

## `sources/bpf-next/drivers/gpu/drm/gud/gud_internal.h`
- Purpose: private shared definitions for the GUD driver family.
- Important symbols: `struct gud_device`, USB transfer prototypes, flush/CRTC/plane helper prototypes, internal transfer formats `GUD_DRM_FORMAT_R1` and `GUD_DRM_FORMAT_XRGB1111`, and conversion helpers between protocol pixel formats and DRM fourcc/display modes.
- Dependencies/integration: included by both connector and pipe/core modules; the inline helpers are the common translation layer between DRM objects and GUD protocol requests.
- Risks: `struct gud_device` mixes transport state, damage tracking, and statistics, so locking discipline (`ctrl_lock`, `damage_lock`) is central; internal pseudo-fourcc formats are intentionally not exposed to userspace.
- Study notes: this header is the best compact map of GUD’s internal architecture and data ownership.

## `sources/bpf-next/drivers/gpu/drm/gud/gud_pipe.c`
- Purpose: primary plane/flush path for GUD, including framebuffer conversion, optional LZ4 compression, USB bulk upload, damage coalescing, async flushing, and atomic check/update hooks.
- Important symbols: `gud_prep_flush()`, `gud_flush_rect()`, `gud_flush_damage()`, `gud_fb_queue_damage()`, `gud_plane_atomic_check()`, `gud_crtc_atomic_enable()/disable()`, `gud_plane_atomic_update()`.
- Dependencies: DRM damage and format-conversion helpers, USB scatter-gather bulk transfers, LZ4, workqueues, and connector property packing via `gud_connector_fill_properties()`.
- Integration role: converts DRM shadow or imported framebuffer updates into the device’s transfer format, sends `SET_STATE_CHECK` and enable/commit control requests, then streams pixel data over the bulk endpoint.
- Risks: big-endian support is explicitly marked dubious; async flushing uses a shadow buffer and coalesced damage region, which trades latency for reduced blocking and adds statefulness; compression fallback retries by disabling compression when LZ4 fails.
- Study notes: the driver’s performance behavior is mostly here; understand the distinction between control transfers (`SET_BUFFER`, state requests) and bulk pixel uploads.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/Kconfig`
- Purpose: top-level Kconfig aggregator for Hisilicon DRM subdrivers.
- Important symbols/configuration: `source` entries for `hibmc` and `kirin`.
- Dependencies/integration: purely build-structure wiring; no standalone config symbol here.
- Risks: ordering matters only for organization.
- Study notes: confirms this directory is a subtree container, not a driver itself.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/Makefile`
- Purpose: top-level build aggregator for Hisilicon DRM subdirectories.
- Important symbols/configuration: conditional inclusion of `hibmc/` and `kirin/`.
- Dependencies/integration: mirrors the Kconfig split.
- Risks: none visible.
- Study notes: simple source tree routing file.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/Kconfig`
- Purpose: Kconfig entry for the Hisilicon Hibmc DRM driver.
- Important symbols/configuration: `config DRM_HISI_HIBMC`, `depends on DRM && PCI`, and selected helpers for KMS, DP helper, VRAM, TTM, and I2C bit-banging.
- Dependencies/integration: declares this as a PCI DRM driver with VRAM/TTM memory management and DisplayPort plus I2C support.
- Risks: helper selections imply a comparatively featureful driver stack; any missing dependency disables the driver entirely.
- Study notes: the selected `DRM_DISPLAY_DP_HELPER` matches the DP AUX/link code in this subset.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/Makefile`
- Purpose: build composition for the Hibmc DRM driver.
- Important symbols/configuration: object list includes core DRM pieces plus DP submodule objects (`dp_aux.o`, `dp_link.o`, `dp_hw.o`, `dp_serdes.o`) and `hibmc_drm_dp.o`.
- Dependencies/integration: shows DP support is compiled into the main `hibmc-drm.o` module rather than a separate module.
- Risks: none visible; useful primarily for code navigation.
- Study notes: DP support is spread across multiple dedicated compilation units.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_aux.c`
- Purpose: DisplayPort AUX channel implementation for Hibmc, including register-level AUX read/write packing, transfer execution, timeout/reset handling, and `drm_dp_aux` registration.
- Important symbols: `hibmc_dp_aux_reset()`, `hibmc_dp_aux_read_data()`, `hibmc_dp_aux_write_data()`, `hibmc_dp_aux_build_cmd()`, `hibmc_dp_aux_parse_xfer()`, `hibmc_dp_aux_xfer()`, `hibmc_dp_aux_init()`.
- Dependencies: MMIO accessors, `readl_poll_timeout()`, DP helper request/reply constants, register masks from `dp_reg.h`, and locking/register-write helper macros from `dp_comm.h`.
- Integration role: implements the `drm_dp_aux.transfer` callback used for DPCD/I2C-over-AUX communication and stores the initialized aux object back into `dp_dev`.
- Risks: request parsing is tightly tied to controller-specific status encoding; read/write reply handling distinguishes native versus I2C semantics and partial reads with `-EBUSY`; AUX block reset is used as recovery on timeout.
- Study notes: this file is the protocol engine between generic DRM DP helpers and controller registers; the command builder and parse path are the two key points to verify against hardware docs.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_comm.h`
- Purpose: common DP-private types and helper macros for the Hibmc DP implementation.
- Important symbols: `struct hibmc_dp_link`, `struct hibmc_dp_dev`, `HIBMC_DP_LANE_NUM_MAX`, `dp_field_modify`, and `hibmc_dp_reg_write_field`.
- Dependencies/integration: shared by AUX/link/serdes code; wraps MMIO field updates under `dp->lock` and stores DP link caps, training state, DPCD cache, branch info, and AUX handle in one device struct.
- Risks: `hibmc_dp_reg_write_field` is a macro with internal declarations and lock/unlock side effects, so misuse inside complex control flow could be subtle; struct fields imply concurrent access concerns around link training and AUX.
- Study notes: this is the core private state container for Hibmc DP, and the macro-based field writer is the main synchronization primitive visible here.

## `sources/bpf-next/drivers/gpu/drm/hisilicon/hibmc/dp/dp_config.h`
- Purpose: DP-specific constant configuration values for Hibmc hardware programming.
- Important symbols/configuration: bits-per-pixel, symbol-per-clock, MSA constants, reset/clock-enable masks, sync delay macro, and validation/link-rate constants such as `DP_MODE_VALI_CAL`.
- Dependencies/integration: likely consumed by other DP hardware/link code in the same directory; in this subset it serves as a constant table rather than executable logic.
- Risks: constants are hardware-tuned magic numbers with little local derivation; wrong use would silently misprogram timing/training.
- Study notes: treat this as board/IP configuration data and cross-check where each constant feeds hardware setup.
