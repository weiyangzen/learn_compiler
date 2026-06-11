## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.c`
- Purpose: core OMAP DRM GEM implementation for buffer creation, mmap fault handling, page attachment, DMA/cache sync, TILER/DMM pinning, PRIME scatter-gather export support, debugfs description, and lifecycle management.
- Important symbols: `struct omap_gem_object` extends `drm_gem_object` with `flags`, tiled geometry (`width/height`), `roll`, `lock`, `dma_addr`, `pin_cnt`, `sgt`, `block`, `pages`, `dma_addrs`, `vaddr`; internal flags `OMAP_BO_MEM_DMA_API`, `OMAP_BO_MEM_SHMEM`, `OMAP_BO_MEM_DMABUF`; `omap_gem_object_funcs` wires `.free/.export/.mmap/.vm_ops`.
- Key logic: buffer backing is chosen in `omap_gem_new()` from flags and `priv->has_dmm`; contiguous scanout may use `dma_alloc_wc`, other objects are shmem-backed, tiled buffers are always shmem-backed and remapped through TILER. `omap_gem_fault()` dispatches to 1D vs 2D handlers, with 2D faults using per-format `usergart` scratch mappings.
- Dependencies: DRM GEM/VMA/PRIME helpers, Linux DMA mapping, shmem, SG tables, vm fault APIs, and OMAP-specific DMM/TILER helpers such as `tiler_reserve_*`, `tiler_pin`, `tiler_ssptr`, `tiler_stride`.
- Integration role: this is the memory-management backbone used by dumb buffers, framebuffer pinning, PRIME import/export, fbdev rolling, resume re-pin, and userspace mmap paths.
- Risks: complicated cache-coherency model for cached shmem pages depends on `dma_addrs[] == 0` meaning CPU ownership; `omap_gem_unpin_locked()` frees `sgt` on last unpin for non-contiguous objects, so callers must respect pin/sg lifetime; `omap_gem_init()` leaks reserved TILER blocks on early failure paths visible here; several comments note incomplete dynamic page detach semantics.
- Study notes: trace `omap_gem_pin()`/`omap_gem_unpin()` and `omap_gem_get_sg()` together; tiled mmap behavior is unusual because userspace sees a synthesized page-aligned “usergart” view rather than direct physical layout.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem.h`
- Purpose: public interface for OMAP GEM object management across the driver.
- Important symbols: constructors (`omap_gem_new`, `omap_gem_new_dmabuf`, `omap_gem_new_handle`), dumb buffer hooks, mmap helpers, PRIME hooks, pin/unpin, page access, SG access, DMA sync, tiled stride/rotated address helpers.
- Dependencies: forward-declares DRM, DMA-BUF, VM, SG, and page types; consumers need OMAP-specific flag definitions from other headers.
- Integration role: used by framebuffer, PRIME, fbdev, and scanout/plane code to pin buffers, access DMA addresses, or expose mmap offsets.
- Risks: interface exposes low-level lifetime-sensitive helpers (`get_pages`, `get_sg`, `pin`) without encoding ownership in types; callers must follow pairing rules documented in implementation.
- Study notes: header reveals the driver’s abstraction boundary well; compare with `omap_gem.c` to see which routines are safe in atomic vs sleeping context.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_gem_dmabuf.c`
- Purpose: DMA-BUF export/import glue for OMAP GEM objects.
- Important symbols: `omap_dmabuf_ops`, `omap_gem_prime_export()`, `omap_gem_prime_import()`, and map/unmap helpers that delegate to `omap_gem_get_sg()`/`omap_gem_put_sg()`.
- Dependencies: Linux DMA-BUF core, DRM PRIME helpers, OMAP GEM helpers, attachment map/unmap APIs.
- Integration role: lets OMAP GEM buffers participate in cross-device buffer sharing. Self-import short-circuits to a GEM refcount bump when the exporting device is the same.
- Risks: `begin_cpu_access` rejects tiled buffers with `-ENOMEM`, which is semantically odd but intentional here; imported attachments are mapped with `DMA_TO_DEVICE`, so understanding bidirectional use requires checking callers elsewhere.
- Study notes: import path stores `obj->import_attach = attach` and leaves cleanup to GEM object teardown via PRIME helpers in `omap_gem_free_object()`.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.c`
- Purpose: interrupt registration, mask management, vblank/framedone enablement, wait-for-IRQ infrastructure, and top-half IRQ dispatch for OMAP DRM.
- Important symbols: `struct omap_irq_wait`, `omap_irq_update()`, `omap_irq_wait_init()/omap_irq_wait()`, `omap_irq_enable_vblank()`, `omap_irq_enable_framedone()`, `omap_irq_handler()`, `omap_drm_irq_install()/uninstall()`.
- Dependencies: DRM vblank core, `omap_drv.h` callbacks (`omap_crtc_*`), DISPC register/IRQ helpers (`dispc_*`), wait queues, spinlocks, ratelimit helpers.
- Integration role: centralizes hardware IRQ mask composition from persistent masks plus transient waiters, then fans interrupts out to DRM vblank accounting, CRTC error/framedone handlers, and synchronous wait users.
- Risks: `omap_irq_wait()` returns `-1` on timeout instead of a standard errno; waiter `count` is decremented once per matching interrupt and can go negative; correctness depends on `wait_lock` discipline around both mask updates and waiter list mutation.
- Study notes: install path pre-enables OCP errors, FIFO underflow IRQs for existing planes, and sync-lost IRQs for all managers; vblank IRQs are toggled dynamically per CRTC.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_irq.h`
- Purpose: declarations for OMAP DRM IRQ control and wait APIs.
- Important symbols: vblank/framedone toggles, install/uninstall, `omap_irq_wait_init`, `omap_irq_wait`.
- Dependencies: only lightweight DRM forward declarations and `u32`.
- Integration role: provides the IRQ surface used by CRTC and driver init code.
- Risks: header exposes opaque waiter allocation semantics; callers need to know that `omap_irq_wait()` frees the waiter.
- Study notes: pair with `omap_irq.c` to understand lifetime and timeout behavior.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.c`
- Purpose: manage assignment of scarce hardware overlays to DRM planes under atomic state.
- Important symbols: `overlay_id_to_name`, `omap_plane_find_free_overlay()`, `omap_overlay_assign()`, `omap_overlay_release()`, `omap_overlay_update_state()`, overlay init/destroy, `omap_hwoverlays_init()/destroy()`.
- Dependencies: DRM atomic global state (`omap_get_global_state()`), OMAP DISPC overlay capability/format queries, `omap_hw_overlay` type from the header.
- Integration role: this is the allocation layer between abstract DRM planes and physical DISPC overlays, including optional dual-overlay allocation for wide planes.
- Risks: assignment failure unwinds only current transaction state; persistent overlay state correctness depends on callers releasing old assignments during atomic check. `omap_overlay_update_state()` disables hardware when an overlay falls out of the global map.
- Study notes: the important data structure is `state->hwoverlay_to_plane`; overlay assignment is transactional and intended to be resolved during atomic check, not during commit.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_overlay.h`
- Purpose: declarations and data structure for overlay objects.
- Important symbols: `struct omap_hw_overlay { idx, name, id, caps; }`, init/destroy/assign/release/update APIs.
- Dependencies: OMAP types like `enum omap_plane_id` and `enum omap_overlay_caps` must come from included driver headers.
- Integration role: header defines the hardware-overlay abstraction consumed by plane state code.
- Risks: no ownership annotations; overlay pointers stored in plane state remain valid only while `priv->overlays[]` lifetime holds.
- Study notes: the `idx` field is the lookup key into global overlay maps and is distinct from hardware `id`.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_plane.c`
- Purpose: OMAP DRM plane implementation with atomic checking, framebuffer pin/unpin, overlay assignment, and DISPC programming.
- Important symbols: `struct omap_plane_state` extends `drm_plane_state` with `overlay` and optional `r_overlay`; `struct omap_plane`; helper callbacks `prepare_fb/cleanup_fb/atomic_check/atomic_update/atomic_disable`; `omap_plane_init()`.
- Dependencies: DRM atomic helpers, GEM plane helper, framebuffer helpers (`omap_framebuffer_*`), DISPC overlay APIs, global overlay state, CRTC helpers, fourcc/format metadata.
- Integration role: validates per-plane visibility/scaling/rotation/zpos, chooses one or two hardware overlays, then programs them during commit with scanout addresses prepared by framebuffer code.
- Risks: dual-overlay split rules for oversized widths are delicate, especially odd-width YUV handling; atomic update disables both overlays if right-overlay setup fails after left overlay succeeded; some validation comments admit real scaling limits are deferred to later DISPC commit checks.
- Study notes: read `omap_plane_atomic_check()` first; it captures the driver’s policy for overlay scarcity, scaling caps, supported formats, and when reassignment occurs.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/omap_plane.h`
- Purpose: public declarations for plane initialization and shared plane property installation.
- Important symbols: `omap_plane_init`, `omap_plane_install_properties`, `is_omap_plane_dual_overlay`.
- Dependencies: DRM plane, mode object, and plane-type forward declarations.
- Integration role: allows the rest of the OMAP DRM driver to create planes and share common properties with CRTCs.
- Risks: dual-overlay predicate assumes plane state is really an `omap_plane_state`.
- Study notes: minimal header; most semantics live in `omap_plane.c`.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/tcm-sita.c`
- Purpose: implements SiTA, a bitmap-based TILER container manager for 1D/2D reservations.
- Important symbols: `r2l_b2t_1d()` searches right-to-left/bottom-to-top for contiguous 1D spans; `l2r_t2b()` searches left-to-right/top-to-bottom for 2D rectangles with alignment/offset constraints; `sita_reserve_1d/2d`, `sita_free`, `sita_init`.
- Dependencies: `tcm.h` interface, Linux bitmap APIs, spinlocks, slab allocation.
- Integration role: concrete allocator behind TILER area reservation, likely used by higher OMAP DMM/TILER code to place tiled mappings.
- Risks: file-global `mask[8]` is reused inside `l2r_t2b()` under the TCM spinlock, so concurrency is serialized per allocator call but the static scratch buffer is still a design smell; comments admit missing cases such as overlapping 4K boundaries and potential stride assumptions.
- Study notes: `slot_stride` and `slot_bytes` drive placement math; the algorithm optimizes for display-friendly geometry rather than general-purpose allocation quality.

## `sources/bpf-next/drivers/gpu/drm/omapdrm/tcm.h`
- Purpose: generic TILER container manager interface plus inline helpers for reservation, freeing, slicing, validation, and geometry calculations.
- Important symbols: `struct tcm`, `struct tcm_area`, inline wrappers `tcm_reserve_1d/2d`, `tcm_free`, `tcm_slice`, `tcm_area_is_valid`, size/width/height helpers, `tcm_1d_limit`, `tcm_for_each_slice`.
- Dependencies: kernel integer/bool/spinlock types and allocator-specific methods populated by implementations like SiTA.
- Integration role: abstraction layer separating TILER placement policy from users of reserved areas.
- Risks: wrappers perform only rudimentary validation and rely on implementations for deeper correctness; 1D and 2D coordinate semantics differ, making misuse easy.
- Study notes: `tcm_slice()` and `tcm_for_each_slice` are important for converting long 1D reservations into row-aligned chunks.

## `sources/bpf-next/drivers/gpu/drm/panel/Kconfig`
- Purpose: Kconfig menu defining the generic DRM panel framework and a large set of individual panel driver options.
- Important symbols/configuration: `config DRM_PANEL` gates panel registration/lookup; each `DRM_PANEL_*` entry declares `tristate`, dependencies such as `DRM_MIPI_DSI`, `SPI`, `BACKLIGHT_CLASS_DEVICE`, and helper selections like `VIDEOMODE_HELPERS`, `DRM_MIPI_DBI`, `DRM_DISPLAY_DSC_HELPER`.
- Dependencies: kernel Kconfig language; symbol relationships determine which panel drivers are buildable.
- Integration role: build-time selection point for panel drivers and the umbrella `Display Panels` menu.
- Risks: dependency/select combinations are ABI-relevant because they pull in specific helper subsystems; some entries expose module naming conventions in help text, which matters for distribution packaging and autoloading.
- Study notes: for this subset, the visible panel source files correspond to `DRM_PANEL_ABT_Y030XX067A`, `DRM_PANEL_ARM_VERSATILE`, ASUS/BOE/AUO options, etc.

## `sources/bpf-next/drivers/gpu/drm/panel/Makefile`
- Purpose: maps `CONFIG_DRM_PANEL_*` symbols to concrete panel object files.
- Important symbols/configuration: `obj-$(CONFIG_...) += panel-....o` entries; one core symbol (`DRM_PANEL_ILITEK_ILI9806E_CORE`) builds a shared object used by two frontends.
- Dependencies: Kbuild object selection.
- Integration role: the file is the exact build manifest tying `Kconfig` choices to compilation units and module naming.
- Risks: filename/symbol mismatches are easy to introduce; here the Makefile is authoritative for object names such as `panel-asus-z00t-tm5p5-n35596.o`.
- Study notes: useful for quickly checking which config symbol owns a source file and whether a driver is monolithic or split.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-abt-y030xx067a.c`
- Purpose: SPI + regmap DRM panel driver for the ABT Y030XX067A 320x480 DPI LCD.
- Important symbols: `struct y030xx067a_info` stores mode table and bus metadata; `y030xx067a_init_sequence[]` is the register-programming blob; panel ops implement `prepare/unprepare/enable/disable/get_modes`.
- Dependencies: SPI regmap, regulator, reset GPIO, DRM panel core, optional OF backlight, media-bus-format descriptors.
- Integration role: registers a DPI connector panel with two fixed modes (60/50 Hz), supplies physical dimensions, RGB888 bus format, and bus flags.
- Risks: init sequence is opaque hardware magic with no readback/validation; probe relies on OF match data being present; enable path assumes `REG06_XPSAVE` flips panel display state correctly.
- Study notes: a clean example of a small regmap-backed panel; the mode metadata and bus flags are as important as the init sequence.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-arm-versatile.c`
- Purpose: platform DRM panel driver for autodetected ARM Versatile/RealView TFT daughterboard panels.
- Important symbols: `struct versatile_panel_type` lookup table keyed by `SYS_CLCD` ID bits; `versatile_panel_probe()` reads syscon register, identifies the panel, and optionally finds an IB2 syscon to control backlight/shutdown bits.
- Dependencies: syscon/regmap, platform bus, DRM panel core, display mode helpers.
- Integration role: bridges board-level panel autodetection into a standard DRM panel with one preferred mode and optional IB2 power control.
- Risks: unsupported or VGA IDs cause `-ENODEV`; probe depends on parent `of_node` syscon wiring. Only IB2 panels get explicit enable/disable sequencing.
- Study notes: unlike most panel drivers here, no regulators or GPIOs are managed directly; panel identity comes from system controller straps.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-asus-z00t-tm5p5-n35596.c`
- Purpose: MIPI DSI video-mode panel driver for the ASUS Z00T TM5P5/NT35596 1080x1920 display, with DCS backlight control.
- Important symbols: `tm5p5_nt35596_on()` sends a long vendor command sequence via `mipi_dsi_multi_context`; `tm5p5_nt35596_bl_ops` implements brightness get/set using DCS brightness commands; `tm5p5_nt35596_mode` encodes timing.
- Dependencies: two regulators (`vdd`, `vddio`), reset GPIO, DRM panel core, MIPI DSI helpers, backlight class.
- Integration role: exposes a DSI panel with integrated backlight object and fixed preferred mode; sets DSI flags for burst video, HSE, no EOT, non-continuous clock, and low-power commands.
- Risks: no explicit `.disable`; teardown is folded into `unprepare`. Brightness ops toggle `MIPI_DSI_MODE_LPM` in-place on the shared `dsi->mode_flags`, so concurrent command expectations matter.
- Study notes: the panel’s bring-up/reset timings are tightly encoded; compare to other DSI drivers here to see common `prepare/unprepare` patterns.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-auo-a030jtn01.c`
- Purpose: SPI 3-wire regmap DRM panel driver for the AUO A030JTN01 320x480 DPI LCD.
- Important symbols: register defines for standby and porch fields, `a030jtn01_prepare()` power/reset/readback/setup sequence, `a030jtn01_has_reg()` readable/writeable register mask, fixed 60/50 Hz modes.
- Dependencies: SPI with `SPI_MODE_3 | SPI_3WIRE`, regmap, regulator, reset GPIO, optional OF backlight, DRM panel core.
- Integration role: similar to the ABT panel but with a smaller register map and an explicit porch programming step after reset.
- Risks: driver relies on a seemingly mandatory dummy `regmap_read()` after reset to avoid bad colors; that hardware quirk is undocumented and fragile. `spi_get_device_match_data()` expects ID-table data rather than OF `.data`.
- Study notes: this file is useful for studying how a driver encodes non-obvious silicon quirks in comments close to the workaround.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-bf060y8m-aj0.c`
- Purpose: MIPI DSI OLED panel driver for BOE BF060Y8M-AJ0 on SW43404, with multiple supply rails and DCS backlight.
- Important symbols: five-supply enum and bulk array, `boe_bf060y8m_aj0_on()/off()` command sequences, voltage/current validation in `boe_bf060y8m_aj0_init_vregs()`, nonlinear backlight properties.
- Dependencies: MIPI DSI, regulator bulk APIs, reset GPIO, backlight class, DRM panel core.
- Integration role: models a more demanding phone OLED power sequence with explicit ELVDD/ELVSS handling, supported-voltage checks, and brightness control through DCS.
- Risks: voltage-support checks use `regulator_is_supported_voltage()` and return raw failures, so fixed regulators or incomplete regulator ops could affect probe behavior; `EL_VSS` validation treats a negative rail as a positive magnitude range, which is intentional but worth noticing.
- Study notes: `panel.prepare_prev_first = true` signals ordering requirements relative to attached bridge/host behavior.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-himax8279d.c`
- Purpose: MIPI DSI panel driver for BOE Himax8279d panels, with separate 8-inch and 10-inch init command tables.
- Important symbols: `struct panel_desc` captures mode, bus, lane count, and vendor command list; `send_mipi_cmds()` iterates `struct panel_cmd { cmd, data }`; two huge `on_cmds` arrays select hardware tuning by OF match.
- Dependencies: three control GPIOs (`enable`, `pp33`, `pp18`), DRM panel core, MIPI DSI DCS APIs, no regulator framework use here.
- Integration role: provides fixed timing + bring-up sequencing for two closely related panels, attaching as a DSI connector and using OF backlight.
- Risks: command encoding is limited to single-byte command + single-byte payload, so the driver cannot express more complex packets without format changes; power control is GPIO-only, which assumes board regulators are handled elsewhere.
- Study notes: the panel-desc pattern here is reusable when multiple variants share code but differ in command tables and physical size.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-td4320.c`
- Purpose: generated MIPI DSI panel driver for BOE TD4320 1080x2340 video-mode panel.
- Important symbols: constant supply list (`iovcc`, `vsn`, `vsp`), `boe_td4320_on()/off()` sequences, fixed mode via `drm_connector_helper_get_modes_fixed()`.
- Dependencies: regulator bulk const helpers, reset GPIO, MIPI DSI multi-context helpers, optional backlight via DT.
- Integration role: straightforward modern DSI panel driver using fixed timings, bulk-managed rails, and `prepare_prev_first`.
- Risks: generated command tables are opaque and unvalidated; off sequence switches out of LPM and sleeps fixed intervals, so timing sensitivity is encoded but not explained.
- Study notes: a good minimal example of recent generated DSI-panel style in DRM.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-th101mb31ig002-28a.c`
- Purpose: MIPI DSI LCD panel driver supporting two compatible panels (`boe,th101mb31ig002-28a` and `starry,er88577`) through `panel_desc` variants.
- Important symbols: `struct panel_desc` includes mode, DSI format/flags, init callback, and several timing-policy booleans/delays; `boe_th101mb31ig002_enable()` and `starry_er88577_init_cmd()` are distinct initialization sequences; orientation is read from DT and exposed through panel ops.
- Dependencies: single `power` regulator, `enable` GPIO, optional `reset` GPIO, MIPI DSI helpers, OF panel orientation, OF backlight.
- Integration role: provides a shared framework for closely related 800x1280 panels with different DSI command sequences and reset/LP11 requirements.
- Risks: `prepare()` may send a DSI NOP before reset if `lp11_before_reset` is set, so host behavior before panel reset is part of the ABI; long sequencing delays are descriptor-driven and easy to break if copied incorrectly.
- Study notes: this file is a strong example of how to factor timing/power-policy differences into data rather than duplicating driver bodies.

## `sources/bpf-next/drivers/gpu/drm/panel/panel-boe-tv101wum-ll2.c`
- Purpose: generated MIPI DSI panel driver for BOE TV101WUM-LL2 1200x1920 panel.
- Important symbols: two-supply bulk list (`vsp`, `vsn`), reset pulse train, `boe_tv101wum_ll2_on()/off()` command sequences, fixed mode helper.
- Dependencies: regulator bulk const helpers, reset GPIO, MIPI DSI helpers, OF backlight.
- Integration role: another fixed-function DSI panel driver; configures 4 lanes, RGB888, video burst + HSE, and uses `prepare_prev_first`.
- Risks: no explicit `display_info.bpc` assignment, relying on default DRM behavior as noted in comment; error handling in `unprepare()` ignores DSI failures and forcibly powers down, which is practical but can hide panel-state issues.
- Study notes: the command sequence mixes DCS and generic writes and toggles LPM on/off around on/off flows, mirroring common mobile panel expectations.
