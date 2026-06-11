## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_drv.c`
- Main DRM/KMS entrypoint for ARM PL110/PL111 CLCD over the AMBA bus. It allocates `drm_device`, discovers panel/bridge endpoints from DT, selects variant quirks, wires IRQ/MMIO, and registers fbdev/KMS support.
- Important symbols: `pl111_modeset_init()` sets mode limits and attaches a bridge; `pl111_amba_probe()/remove()/shutdown()` manage lifecycle; `pl111_gem_import_sg_table()` rejects PRIME imports when device-specific reserved memory is enforced; `pl111_id_table` maps AMBA IDs to `pl111_variant_data`.
- Dependencies: Linux AMBA/OF/reserved-memory APIs, DRM atomic helpers, panel/bridge helpers, GEM DMA helpers, and local variant hooks from `pl111_versatile.*` and `pl111_nomadik.*`.
- Integration role: central coordinator for variant-specific setup, display-pipe init (`pl111_display_init()` from unseen code), vblank enablement, and user-visible DRM registration.
- Risks/study notes: comments already call out a pageflip/vsync race and missing state readback; endpoint scan keeps the last panel/bridge found rather than enforcing a single match; reserved-memory mode intentionally narrows dma-buf interoperability.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_nomadik.c`
- Tiny platform quirk helper for Nomadik STn8815 systems using the PL11x-compatible LCDC block.
- `pl111_nomadik_init()` looks up the PMU syscon by compatible string and clears `PMU_CTRL_LCDNDIF` so the CLCD path is selected instead of MDIF.
- Dependencies: `syscon_regmap_lookup_by_compatible()`, `regmap_update_bits()`, DRM logging.
- Integration role: optional side-effect init called from probe to fix SoC-level display muxing before normal modeset work.
- Risk/study note: silent no-op if the syscon is absent or incompatible, so platform mux problems can look like a dead display rather than a hard probe failure.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_nomadik.h`
- Declares the Nomadik init hook, with a `CONFIG_ARCH_NOMADIK` stub for non-Nomadik builds.
- Intended dependency surface is minimal: only `struct drm_device` is used by signature, though this header forward-declares only `struct device`.
- Integration role: lets generic PL111 probe code call Nomadik setup unconditionally.
- Risk/study note: the include guard is broken because `#endif` closes it before the declarations; repeated inclusion can redeclare `pl111_nomadik_init()`. It also relies on `struct drm_device` being declared indirectly elsewhere.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_versatile.c`
- Platform adaptation layer for ARM reference boards (Integrator, IM-PD1, Versatile, RealView, Versatile Express). It translates DT/syscon presence into PL11x variant quirks and board-specific connector-mux programming.
- Important symbols: `pl111_versatile_init()` selects `priv->variant` and optional `variant_display_enable/disable` callbacks; `pl111_vexpress_clcd_init()` uses the VExpress config bus to mux DVI between motherboard/core-tile graphics.
- Dependencies: OF matching, syscon/regmap, VExpress config API, DRM fourcc definitions, and `pl111_drm.h` variant structures/register constants.
- Integration role: overrides generic PL110/PL111 assumptions with board-level register layout quirks, pixel-format capability tables, broken clock/vblank flags, and connector power/mux sequencing.
- Risks/study notes: `versatile_syscon_map` is a file-global singleton, so the code assumes effectively one active syscon context; several enable callbacks log unsupported formats but still continue, which can degrade into misprogrammed output instead of hard failure.

## `sources/bpf-next/drivers/gpu/drm/pl111/pl111_versatile.h`
- Small public header for the Versatile-family init hook.
- Exposes `pl111_versatile_init(struct drm_device *, struct pl111_drm_dev_private *)` and includes `pl111_drm.h` for the private struct definition.
- Integration role: bridge between the generic driver and board-quirk implementation.
- Study note: include guard is correct, but `#include "pl111_drm.h"` sits before it, so repeated inclusion still reprocesses that dependency.

## `sources/bpf-next/drivers/gpu/drm/qxl/Kconfig`
- Kconfig entry for the QXL virtual GPU DRM driver.
- `DRM_QXL` depends on `DRM`, `PCI`, and `HAS_IOPORT`; it selects modern DRM/TTM/EXEC helpers plus `CRC32`.
- Integration role: enables the virtualization-oriented KMS driver used with SPICE/QXL guests.
- Risk/study note: help text explicitly warns this is only useful with matching userspace/X.org support, which matches the driver’s legacy/virtualized deployment assumptions.

## `sources/bpf-next/drivers/gpu/drm/qxl/Makefile`
- Build manifest for the QXL driver object.
- `qxl-y` links the driver from command/ring, KMS, TTM, GEM, ioctl, PRIME, IRQ, release, and debugfs pieces into `qxl.o`.
- Integration role: shows subsystem split: `qxl_kms.c` for hardware init, `qxl_display.c` for modeset, `qxl_release.c` for fence/release handling, and `qxl_ttm.c` for memory management.
- Study note: `qxl_release.o` is part of the build even though many release-path helpers are consumed across nearly every other source file.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_cmd.c`
- Implements ring-buffer push/pop logic plus host I/O commands, surface lifecycle, and garbage collection of completed releases.
- Important symbols: `qxl_ring_create()/push()/pop()/check_idle()`, `qxl_io_*` helpers, `qxl_surface_id_alloc()/dealloc()`, `qxl_hw_surface_alloc()/dealloc()`, `qxl_garbage_collect()`.
- Dependencies: QXL shared-memory ABI from `qxl_dev.h`, BO helpers from `qxl_object.*`, release tracking from `qxl_release.*`, wait queues, idr, and DMA reservation fences.
- Integration role: this is the command transport between DRM-side object state and the virtual device’s RAM/IO protocol.
- Risks/study notes: ring indexing uses `idx = prod & (n_elements - 1)`, so ring sizes must stay power-of-two; I/O waits can block up to 5 seconds; surface-ID reaping uses eviction plus fence waits and is a key pressure path when host surface slots are exhausted.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_debugfs.c`
- Debugfs exposure for IRQ counters, buffer inventory, and TTM allocator state.
- Important symbols: `qxl_debugfs_init()` registers built-in files and delegates to `qxl_ttm_debugfs_init()`; `qxl_debugfs_add_files()` lets other components extend debugfs once per file table.
- Dependencies: DRM debugfs APIs, QXL GEM object list, DMA reservation iteration.
- Integration role: operational introspection only; it does not alter device behavior.
- Risk/study note: buffer listing walks `qdev->gem.objects` without obvious external locking here, so interpretation is observational/debug-oriented rather than strongly consistent.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_dev.h`
- Core ABI header copied from `spice-protocol`, defining the packed ROM/RAM layout, command structures, cursor/image formats, ring headers, and monitor config schema shared with the device.
- Important symbols: `struct qxl_rom`, `struct qxl_ram_header`, `struct qxl_command`, `struct qxl_drawable`, `struct qxl_surface_cmd`, `struct qxl_monitors_config`, IO port enum values, interrupt bits, and format enums.
- Dependencies: only Linux integer types; `#pragma pack(push, 1)` makes binary layout stability explicit.
- Integration role: every ring write, RAM header access, ioctl relocation, and host/guest object encoding depends on these definitions being ABI-accurate.
- Risks/study notes: comments repeatedly say “append only” for compatibility; any field reordering breaks the device ABI. Endianness is implicitly little-endian on-the-wire, and packed accesses can be fragile on unusual architectures.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_display.c`
- Full DRM modeset/display implementation: CRTCs, planes, connectors, client monitor config ingestion, dumb-shadow composition, primary/cursor updates, and framebuffer dirty handling.
- Important symbols: `qxl_modeset_init()/fini()`, `qxl_display_read_client_monitors_config()`, `qxl_crtc_update_monitors_config()`, `qxl_primary_atomic_*`, `qxl_cursor_atomic_*`, `qxl_create_monitors_object()`.
- Dependencies: DRM atomic/KMS helpers, vblank helpers, CRC32, QXL command/image helpers, BO pin/vmap helpers, and the monitor config ABI structures.
- Integration role: translates DRM state into QXL primary-surface changes, cursor commands, and host monitor topology updates.
- Risks/study notes: mode validation is effectively VRAM-size based (`width * height * 4 <= vram_size`), not full bandwidth-aware; dumb-buffer handling relies on a shared shadow surface spanning heads; client monitor config is accepted only if ROM CRC matches, with short retries to avoid torn reads.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_draw.c`
- Builds QXL draw commands for dirty framebuffer updates by packaging clipped source image data into a `QXL_DRAW_COPY` drawable.
- Important symbols: `alloc_clips()`, `drawable_set_clipping()`, `make_drawable()`, `qxl_draw_dirty_fb()`.
- Dependencies: release allocator, image allocator/init code, BO mapping helpers, DRM clip rectangles, and QXL drawable/image ABI structs.
- Integration role: main software blit path from a DRM framebuffer into the virtual device command stream.
- Risks/study notes: `qxl_draw_dirty_fb()` mutates the first incoming clip rectangle in place when applying `dumb_shadow_offset`; that is safe only if callers treat the clip array as disposable. It computes one bounding image for all clips, so sparse clip sets can over-copy data.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.c`
- PCI/DRM driver entrypoint for QXL, including probe/remove, power management, ioctl table registration, and module parameters.
- Important symbols: `qxl_pci_probe()`, `qxl_pci_remove()`, `qxl_drm_freeze()/resume()`, `qxl_pm_ops`, `qxl_ioctls`, module params `modeset` and `num_heads`.
- Dependencies: PCI/VGA arbitration, DRM fbdev/atomic helpers, KMS init from `qxl_display.c`, hardware init from `qxl_kms.c`.
- Integration role: top-level orchestration from PCI enumeration through hardware init, modeset init, DRM registration, and suspend/resume recovery.
- Risks/study notes: driver refuses revisions `< 4`; legacy VGA I/O ownership is only taken for older revisions; suspend waits for rings to drain and GC to finish, so stuck host/device state can stall PM paths.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_drv.h`
- Central internal header defining driver-private structs, constants, and cross-file function prototypes.
- Important symbols: `struct qxl_bo`, `struct qxl_release`, `struct qxl_device`, `QXL_INTERRUPT_MASK`, `qxl_bo_physical_address()`, and subsystem APIs spanning display, releases, GEM, IRQ, PRIME, TTM, and ioctls.
- Dependencies: DRM core/TTM headers, `drm/qxl_drm.h` UAPI, and the binary ABI header `qxl_dev.h`.
- Integration role: shared contract binding the whole driver together; nearly every `.c` file includes it.
- Risks/study notes: `qxl_bo_physical_address()` has an inline TODO noting unsynchronized reads of `bo->tbo.resource->start`; many fields have implicit locking contracts documented only by comments.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_dumb.c`
- Implements dumb-buffer allocation for userspace KMS clients.
- `qxl_mode_dumb_create()` computes pitch/size, maps 16bpp to `SPICE_SURFACE_FMT_16_565` and 32bpp to `SPICE_SURFACE_FMT_32_xRGB`, creates a CPU-domain GEM object, marks it `is_dumb`, and returns handle/pitch.
- Dependencies: GEM object creation helpers and QXL surface-format enums.
- Integration role: entrypoint for generic dumb clients, later paired with shadow-surface handling in `qxl_display.c`.
- Risk/study note: pitch/size arithmetic is straightforward and visible, with no overflow checks in this file.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_gem.c`
- Thin GEM lifecycle layer on top of QXL BO/TTM objects.
- Important symbols: `qxl_gem_object_create()`, `qxl_gem_object_create_with_handle()`, `qxl_gem_object_free()`, `qxl_gem_init()/fini()`.
- Dependencies: BO creation/eviction helpers and the per-device GEM object list protected by `qdev->gem.mutex`.
- Integration role: creates DRM-visible handles/objects while delegating placement and storage to `qxl_object.c` and `qxl_ttm.c`.
- Risks/study notes: `qxl_gem_object_free()` always calls `qxl_surface_evict()` before `ttm_bo_fini()`, so surface teardown is coupled to final GEM release; `create_with_handle()` returns `-ENOMEM` for any creation failure, losing the original error code.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_image.c`
- Encodes raw framebuffer bytes into a `struct qxl_image` plus one data chunk BO for transmission in draw commands.
- Important symbols: `qxl_image_alloc_objects()`, `qxl_image_init_helper()`, `qxl_image_init()`, `qxl_image_free_objects()`.
- Dependencies: release-managed BO allocation, atomic BO page mapping, QXL bitmap/image ABI.
- Integration role: feeds `qxl_draw.c` with host-readable image payloads representing dirty framebuffer regions.
- Risks/study notes: only a single chunk is allocated, so very large images rely on that BO being large enough; only 1/24/32-bit image depths are accepted; `hash` is unused and hints at unfinished caching/dedup ideas.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_ioctl.c`
- Implements QXL-specific DRM ioctls for buffer allocation/mapping, execbuffer submission, surface updates, capability queries, and surface allocation.
- Important symbols: `qxl_alloc_ioctl()`, `qxl_map_ioctl()`, `qxl_execbuffer_ioctl()`, `qxl_update_area_ioctl()`, `qxl_getparam_ioctl()`, `qxl_clientcap_ioctl()`, `qxl_alloc_surf_ioctl()`.
- Dependencies: UAPI structs from `drm/qxl_drm.h`, BO lookup/reservation, relocation patching helpers, release submission path, and QXL ROM fields.
- Integration role: userspace command ingress, especially `execbuffer`, which copies commands into release BOs and applies relocations to physical addresses or surface IDs.
- Risks/study notes: execbuffer only accepts draw commands here; command payloads must exclude the leading `qxl_release_info`; several failure paths collapse underlying errors to `-ENOMEM`, which can obscure diagnosis.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_irq.c`
- IRQ handler and setup for QXL shared-RAM interrupt delivery.
- Important symbols: `qxl_irq_handler()` clears `ram_header->int_pending`, updates atomic counters, wakes waiters, schedules GC, and kicks client-monitor-config work; `qxl_irq_init()` installs the shared PCI IRQ and initializes wait queues/work.
- Dependencies: PCI IRQ API, RAM header ABI, display config worker in `qxl_display.c`.
- Integration role: completion path for command processing, cursor events, async I/O commands, and hotplug-style monitor topology changes.
- Risks/study notes: interrupt acknowledgement is partly RAM-based and partly via `QXL_IO_UPDATE_IRQ`; if host/device state desynchronizes, waits in command paths can hang behind missing IRQ progress.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_kms.c`
- Low-level hardware/device initialization for QXL memory maps, ROM/RAM validation, ring creation, memslot setup, reset, and teardown.
- Important symbols: `qxl_device_init()/fini()`, `qxl_check_device()`, `setup_slot()/setup_hw_slot()`, `qxl_reinit_memslots()`, GC worker hookup.
- Dependencies: PCI BAR layout, io-mapping/ioremap, ROM/RAM ABI structs, TTM init, ring helpers, IRQ init, and host I/O reset/memslot commands.
- Integration role: bridges the PCI function into a working QXL transport before higher DRM/KMS layers start using it.
- Risks/study notes: ROM magic/version checks are the first hard ABI gate; teardown waits for outstanding releases after `qxl_io_notify_oom()`, so a wedged host can lengthen shutdown; the code prefers BAR4 for surfaces if present, else BAR1.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.c`
- Core BO implementation on top of TTM: creation, placement selection, pin/vmap helpers, atomic page mapping, surface-ID validation, and eviction helpers.
- Important symbols: `qxl_bo_create()`, `qxl_ttm_placement_from_domain()`, `qxl_bo_vmap_locked()`, `qxl_bo_kmap_atomic_page()`, `qxl_bo_check_id()`, `qxl_surf_evict()/qxl_vram_evict()`.
- Dependencies: TTM object APIs, io-mapping fast paths, GEM object funcs, and surface allocation helpers from `qxl_cmd.c`.
- Integration role: storage/mapping substrate used by all command, image, release, and framebuffer paths.
- Risks/study notes: atomic page mapping falls back to full vmap for system-memory objects; move notifications evict surfaces when leaving `TTM_PL_PRIV`; object destruction again triggers `qxl_surface_evict()`, so surface lifecycle is defended in multiple layers.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_object.h`
- Public BO helper header.
- Provides inline reserve/unreserve/size accessors and declares BO pin/map/ref APIs plus TTM-placement helpers.
- Integration role: lightweight interface used across command, display, image, release, and ioctl code.
- Study note: reserve path logs non-`-ERESTARTSYS` failures, which helps distinguish contention/restart from genuine BO state problems.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_prime.c`
- Minimal PRIME hooks, mostly intentionally unsupported because QXL is treated as a self-contained virtual GPU.
- `qxl_gem_prime_pin()/unpin()` delegate to BO pin helpers; SG-table export/import return `-ENOSYS`; vmap/vunmap wrap BO mapping helpers.
- Dependencies: GEM/PRIME interfaces and BO helpers.
- Integration role: satisfies DRM driver hooks without enabling real cross-device dma-buf sharing.
- Risk/study note: comments explicitly state the design assumption that no other driver should share buffers with QXL.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_release.c`
- Release/fence subsystem managing host-owned command completions, suballocated release BOs, reservation of dependent BOs, and DMA fence signaling.
- Important symbols: `qxl_alloc_release_reserved()`, `qxl_alloc_surface_release_reserved()`, `qxl_release_list_add()`, `qxl_release_reserve_list()`, `qxl_release_map()/unmap()`, `qxl_release_fence_buffer_objects()`, `qxl_release_free()`.
- Dependencies: idr, drm_exec, DMA fences, BO helpers, and the release ring semantics from the QXL ABI.
- Integration role: every command submission uses a `qxl_release` to hold command memory, track referenced BOs, and signal completion back into dma-resv.
- Risks/study notes: suballocation uses fixed 256-byte / 128-byte slots per page and assumes command sizes fit; fence contexts are synthesized with high bits set, with an in-code warning that real dma-buf export would break this assumption.

## `sources/bpf-next/drivers/gpu/drm/qxl/qxl_ttm.c`
- TTM backend and memory-manager glue for QXL VRAM and surface RAM.
- Important symbols: `qxl_ttm_init()/fini()`, `qxl_ttm_io_mem_reserve()`, `qxl_bo_move()`, `qxl_bo_move_notify()`, `qxl_ttm_debugfs_init()`.
- Dependencies: TTM device/range manager APIs, QXL BO/domain helpers, and eviction callbacks that interact with surface teardown.
- Integration role: defines how QXL BOs live in system memory, VRAM (`TTM_PL_VRAM`), or surface RAM (`TTM_PL_PRIV`) and how they move between them.
- Risks/study notes: moving a surface-memory BO triggers `qxl_surface_evict()` before relocation; IO memory reservations expose BAR-backed offsets for mmap/vmap users; initialization sizes VRAM heap from `rom->ram_header_offset`, not the full BAR.

## `sources/bpf-next/drivers/gpu/drm/radeon/Kconfig`
- Kconfig for the legacy Radeon DRM driver plus optional permanent userptr support.
- `DRM_RADEON` pulls in a broad dependency set: firmware loading, display helpers, TTM, power/backlight/HWMON, I2C, ACPI video/WMI glue, and optional fbdev.
- Integration role: reflects Radeon’s large hardware and platform surface compared with the smaller QXL/PL111 drivers.
- Study note: `DRM_RADEON_USERPTR` simply forces `MMU_NOTIFIER` so full userptr paths are always available when selected.

## `sources/bpf-next/drivers/gpu/drm/radeon/Makefile`
- Build graph for the Radeon driver, including host-tool generation of register safety headers.
- Important symbols/config: `hostprogs := mkregtable`; generated `*_reg_safe.h` files depend on `reg_srcs/*`; `radeon-y` spans display, PM, CS, VM, UVD/VCE, DMA, PRIME, and ASIC-family files; optional objects depend on `MMU_NOTIFIER`, `DRM_FBDEV_EMULATION`, `VGA_SWITCHEROO`, and `ACPI`.
- Integration role: exposes Radeon’s architecture split and the fact that some binary-tooling-relevant headers are generated during build.
- Risk/study note: the generated safe-register headers are part of command submission validation, so build reproducibility for `mkregtable` matters.

## `sources/bpf-next/drivers/gpu/drm/radeon/ObjectID.h`
- BIOS/shared header defining object-type, encoder, connector, router, and generic object IDs plus composed enum-ID macros used by AtomBIOS-style tables.
- Important symbols: `GRAPH_OBJECT_TYPE_*`, `ENCODER_OBJECT_ID_*`, `CONNECTOR_OBJECT_ID_*`, `CONSTRUCTOBJECTFAMILYID`, and many packed `*_ENUM_ID*` macros.
- Dependencies: plain preprocessor and fixed-width IDs; optional `#pragma pack(1)` on `_X86_`.
- Integration role: semantic dictionary for parsing or matching BIOS object tables, especially display topology and encoder/connector routing.
- Risks/study notes: this is effectively ABI data shared with BIOS blobs; some IDs alias each other (`ALMOND`/`NUTMEG` both `0x22`), so callers must interpret values in context.

## `sources/bpf-next/drivers/gpu/drm/radeon/atom-bits.h`
- Small accessor helper header for reading unaligned little-endian ATOM BIOS bytes/words/dwords from an in-memory BIOS image.
- Important symbols: `get_u8/get_u16/get_u32` and convenience macros `U8/U16/U32`, `CU8/CU16/CU32`, `CSTR`.
- Dependencies: caller-specific `ctx` layout; no Linux endianness helpers are used here.
- Integration role: foundational parsing primitive for AtomBIOS interpreters and table readers.
- Risks/study notes: reads are hard-coded little-endian and use raw pointer arithmetic; safety depends entirely on callers validating offsets.

## `sources/bpf-next/drivers/gpu/drm/radeon/atom-names.h`
- Debug-only name tables for ATOM opcodes, table IDs, and IO spaces.
- Important symbols: `atom_op_names`, `atom_table_names`, `atom_io_names`, with corresponding `*_CNT` constants enabled only under `ATOM_DEBUG`.
- Dependencies: `atom.h` and compile-time `ATOM_DEBUG`.
- Integration role: improves tracing/log readability during AtomBIOS interpreter debugging without affecting release builds.
- Study note: counts are fixed constants; if opcode/table enums drift, these arrays can silently become incomplete or mismatched.

## `sources/bpf-next/drivers/gpu/drm/radeon/atom-types.h`
- Minimal type-alias header aligning ATOM parser code with kernel integer types.
- Defines `USHORT`, `ULONG`, `UCHAR` and derives `ATOM_BIG_ENDIAN` from `__BIG_ENDIAN` unless already provided.
- Integration role: compatibility shim for older AtomBIOS code style and cross-platform parser logic.
- Study note: endianness selection is compile-time only; real parsing still relies on helper code like `atom-bits.h` to interpret BIOS data consistently.
