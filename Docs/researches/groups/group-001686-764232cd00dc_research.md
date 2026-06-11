## `sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.c`
- Purpose: emulates guest EDID reads for a vGPU over two transport paths: legacy GMBUS MMIO (`PCH_GMBUS0-3`) and DP AUX channel I2C-over-AUX.
- Important symbols: `edid_get_byte()` enforces read sequencing and bounds against `EDID_SIZE`; `gmbus0_mmio_write()` selects a port and marks EDID availability; `gmbus1_mmio_write()` interprets cycle type, byte count, index mode, and stop semantics; `gmbus3_mmio_read()` returns up to 4 EDID bytes and advances the emulated phase; `intel_gvt_i2c_handle_aux_ch_write()` handles AUX control/data writes and returns ACK/data; `intel_vgpu_init_i2c_edid()` resets the whole emulation state.
- Dependencies: relies on `struct intel_vgpu.display.i2c_edid`, virtual MMIO accessors `vgpu_vreg*`, port helpers such as `intel_vgpu_has_monitor_on_port()`, `intel_vgpu_port_is_dp()`, and many hardware bit definitions from DRM/i915 display headers.
- Integration role: sits on the MMIO emulation path for guest display probing, translating guest register traffic into reads from per-port virtual EDID blobs and updating status bits the guest driver expects.
- Risks: sequencing is deliberately narrow and EDID-only; unsupported target addresses are mostly ignored, `gmbus3_mmio_write()` is treated as a warning path, several behaviors are approximated for virtualization (“HW always ready”, collapsed stop timing), and AUX write/index flows are explicitly incomplete.
- Study notes: track state transitions through `intel_vgpu_i2c_edid.state`, `gmbus.phase`, `target_selected`, and `edid_available`; the file is easiest to read as two finite-state machines sharing one EDID cursor.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/edid.h`
- Purpose: defines the EDID/I2C emulation state carried inside each vGPU.
- Important symbols: `EDID_SIZE`, `EDID_ADDR`, `struct intel_vgpu_edid_data`, `enum gmbus_cycle_type`, `enum gvt_gmbus_phase`, `struct intel_vgpu_i2c_gmbus`, `struct intel_vgpu_i2c_aux_ch`, `enum i2c_state`, and `struct intel_vgpu_i2c_edid`.
- Dependencies: only pulls `linux/types.h` plus forward declaration of `struct intel_vgpu`; implementation hooks are declared for GMBUS/AUX handlers and reset.
- Integration role: shared contract between `edid.c` and the wider GVT display state in `struct intel_vgpu_display`.
- Risks: comments note that not all hardware-visible registers/phases are modeled; `port` is `unsigned int` but reset uses `-1`, so code depends on consumers not treating it as a normal valid port without checking other flags.
- Study notes: the header’s comments document the intended hardware register model and are important for interpreting the simplified state machine in `edid.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.c`
- Purpose: emulates execlist submission state for a vGPU, including virtual ELSP queueing, status register updates, context-status-buffer (CSB) writes, and virtual context-switch events.
- Important symbols: `context_switch_events[]` maps engine IDs to interrupt events; `switch_virtual_execlist_slot()` swaps running/pending slots; `emulate_execlist_status()` synthesizes execlist status MMIO; `emulate_csb_update()` writes CSB entries both into vGPU MMIO and guest HWSP GPA; `emulate_execlist_schedule_in()` and `emulate_execlist_ctx_schedule_out()` model preemption, lite-restore, element switch, idle/active transitions; `intel_vgpu_submit_execlist()` validates descriptors and turns them into workloads.
- Dependencies: uses `struct intel_vgpu_submission`, per-engine workload queues, guest address translation via `intel_vgpu_gma_to_gpa()`, guest memory writes via `intel_gvt_write_gpa()`, and event injection via `intel_vgpu_trigger_virtual_event()`.
- Integration role: bridges guest ELSP writes into GVT’s workload scheduler while keeping guest-visible execlist MMIO/HWSP state coherent enough for the guest driver.
- Risks: behavior is intentionally model-based, not full hardware scheduling; two-slot virtualization is strict, invalid descriptor content is rejected early, and correctness depends on external workload completion ordering matching the emulated schedule transitions.
- Study notes: read it in two passes: first the virtual slot/state machine (`running_slot`, `pending_slot`, `running_context`), then the workload lifecycle hooks (`prepare_execlist_workload`, `complete_execlist_workload`).

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/execlist.h`
- Purpose: describes execlist descriptor/status binary layouts and the vGPU-side bookkeeping structures used by the emulator.
- Important symbols: bitfield structs `execlist_ctx_descriptor_format`, `execlist_status_format`, `execlist_context_status_pointer_format`, `execlist_context_status_format`; `struct execlist_ring_context` models the first register-state dwords of a logical ring context; `struct intel_vgpu_elsp_dwords`, `intel_vgpu_execlist_slot`, and `intel_vgpu_execlist` hold queued/running state.
- Dependencies: uses `linux/types.h`, forward declarations, and `struct intel_engine_cs`/`struct intel_vgpu` from the wider driver.
- Integration role: ABI-like local schema for interpreting guest-submitted ELSP descriptors and constructing guest-visible status words.
- Risks: bitfield layout is compiler/endianness-sensitive in principle, though this is standard kernel style for tightly coupled platform code; prototypes at the end (`intel_vgpu_clean_execlist`, `intel_vgpu_init_execlist`) are not implemented in the visible `execlist.c`, so the active integration path appears to be through `intel_vgpu_execlist_submission_ops`.
- Study notes: treat these structs as hardware register overlays; understanding the ldw/udw union pairing is essential for following the status writes in `execlist.c`.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.c`
- Purpose: decodes guest display plane register state into normalized framebuffer/cursor metadata usable by GVT.
- Important symbols: format tables `bdw_pixel_formats[]`, `skl_pixel_formats[]`, `cursor_pixel_formats[]`; translators `bdw_format_to_drm()`, `skl_format_to_drm()`, `cursor_mode_to_drm()`; `intel_vgpu_get_stride()` applies tiling-generation-specific stride math; `intel_vgpu_decode_primary_plane()` and `intel_vgpu_decode_cursor_plane()` produce filled output structs.
- Dependencies: consumes many display register macros (`DSPCNTR`, `DSPSURF`, `PIPESRC`, `CURCNTR`, etc.), DRM fourcc definitions, generation checks like `GRAPHICS_VER()`, and GPA translation via `intel_vgpu_gma_to_gpa()`.
- Integration role: converts raw virtual display register state into a higher-level description for display virtualization or userspace-facing framebuffer export paths.
- Risks: only the active pipe is considered, using the first enabled pipe; format support is table-limited; stride rules are generation/tile-format specific and log unsupported combinations rather than handling them; invalid GM addresses fail decoding.
- Study notes: primary-plane decoding splits cleanly by pre-gen9 vs gen9+ register encoding, while cursor decoding is mostly mode lookup plus base/position extraction.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/fb_decoder.h`
- Purpose: provides register-field masks/shifts and the decoded framebuffer/cursor data structures exported by `fb_decoder.c`.
- Important symbols: `_PIPE_*`, `_PRI_PLANE_*`, `_CURSOR_*`, and sprite-related masks; enums `GVT_FB_EVENT` and `DDI_PORT`; structs `intel_vgpu_primary_plane_format`, `intel_vgpu_sprite_plane_format`, and `intel_vgpu_cursor_plane_format`.
- Dependencies: only `linux/types.h` and a forward declaration of `struct intel_vgpu`.
- Integration role: serves as the interface between low-level register decoding and consumers that need normalized surface metadata.
- Risks: sprite-related constants and struct are present, but the visible implementation only decodes primary and cursor planes; consumers must not assume sprite decoding exists from this subset alone.
- Study notes: this header is mostly schema; the struct fields map directly to values populated in `fb_decoder.c`, including both guest GM addresses and translated GPAs.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/firmware.c`
- Purpose: loads or synthesizes a “golden hardware state” blob containing config-space and MMIO snapshots for GVT.
- Important symbols: `struct gvt_firmware_header` defines the on-disk/sysfs binary format; `verify_firmware()` checks magic, version, CRC, sizes, and PCI IDs; `intel_gvt_load_firmware()` requests `i915/gvt/vid_...golden_hw_state`, falls back to sysfs exposure if unavailable/invalid; `expose_firmware_sysfs()` builds a binary sysfs file from live initial state; `intel_gvt_free_firmware()` frees memory and removes sysfs exposure when appropriate.
- Dependencies: kernel firmware loader APIs, CRC32, sysfs binary attributes, `i915->vgpu.initial_cfg_space` / `initial_mmio`, and `intel_gvt_device_info` sizing.
- Integration role: provides the baseline MMIO/config image used by GVT initialization paths when a prebuilt firmware blob exists, while preserving a fallback path that exposes the live-generated state for collection.
- Risks: `intel_gvt_load_firmware()` returns success even when firmware request/verification fails and only sysfs exposure is used; that is intentional fallback behavior but easy to misread as a successful firmware load. Buffer sizing and offsets are tightly coupled to `intel_gvt_device_info`.
- Study notes: the “firmware” here is not microcode; it is a serialized golden register/config snapshot with a small private header.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.c`
- Purpose: implements the core of GVT graphics-memory virtualization: GGTT MMIO emulation, PPGTT shadow page tables, guest-to-host DMA mappings, GMA-to-GPA translation, scratch-page trees, and optional out-of-sync/post-shadow optimizations.
- Important symbols: `intel_gvt_ggtt_validate_range()` validates vGPU GM ranges; `gtt_type_table[]` defines page-table type relationships; `gen8_gtt_pte_ops`/`gen8_gtt_gma_ops` encode platform-specific entry handling and address indexing; `ppgtt_alloc_spt*()`, `ppgtt_populate_spt()`, `ppgtt_invalidate_spt()` manage shadow page tables; `ppgtt_handle_guest_write_page_table_bytes()` is the write-tracking/shadow-update hot path; `intel_vgpu_gma_to_gpa()` walks GGTT/PPGTT to resolve guest graphics addresses; `intel_vgpu_emulate_ggtt_mmio_{read,write}()` virtualize GGTT register accesses; `intel_vgpu_init_gtt()` / `intel_gvt_init_gtt()` build per-vGPU and global state.
- Dependencies: heavily tied to `gtt.h` types, DMA map/unmap helpers, page tracking, guest GPA read/write, engine submission state (`last_ctx` invalidation on GGTT writes), hardware macros like `GEN8_PAGE_PRESENT`, `GEN8_PDE_IPS_64K`, and host GGTT MMIO flushing via `GFX_FLSH_CNTL_GEN6`.
- Integration role: this is the memory-virtualization backbone for GVT. Display decoding, workload submission, and any guest register/context path that needs GM translation eventually depend on these mappings staying coherent.
- Risks: complexity is high and stateful. Notable sharp edges are partial GGTT PTE updates, 64K/2M page splitting, refcounted shadow-page invalidation, optional out-of-sync tracking, and many paths that assume gen8-style 64-bit entries. Large-page support is partial: 1G guest entries are explicitly unsupported, 64K shadowing is always split, and 2M may fall back to splitting.
- Study notes: read in layers: 1. type system and low-level PTE ops, 2. GGTT emulation, 3. PPGTT shadow SPT lifecycle, 4. optimization paths (`post_shadow`, out-of-sync pages), 5. MM object lifetime and translation API. The visible code is enough to reconstruct most invariants.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gtt.h`
- Purpose: declares the GTT/MM abstraction used by GVT and defines the key data structures shared with `gtt.c`.
- Important symbols: `struct intel_gvt_gtt_entry`; operation tables `intel_gvt_gtt_pte_ops` and `intel_gvt_gtt_gma_ops`; enums `intel_gvt_gtt_type` and `intel_gvt_mm_type`; `struct intel_vgpu_mm` for GGTT/PPGTT instances; `struct intel_vgpu_ppgtt_spt`, `intel_vgpu_oos_page`, `intel_vgpu_gtt`, and scratch-page helpers.
- Dependencies: Linux core types, kref/mutex/radix tree, and `gt/intel_gtt.h`.
- Integration role: defines the public API for per-vGPU memory setup, GGTT emulation, PPGTT lookup/lifetime, GPA translation, and synchronization helpers used before workload execution.
- Risks: the header exposes a broad mutable surface, so lifecycle discipline matters: `intel_vgpu_mm_get/put`, `pin/unpin`, and list/radix ownership are central to correctness. The presence of out-of-sync and post-shadow machinery signals nontrivial write-tracking semantics.
- Study notes: understanding the enum taxonomy is key: “entry” types, “pt” types, root entry types, and shadow scratch-page types are all distinct and `gtt.c` uses those distinctions heavily.

## `sources/bpf-next/drivers/gpu/drm/i915/gvt/gvt.h`
- Purpose: umbrella internal header for Intel GVT, wiring together per-vGPU state, per-device state, resource sizing, MMIO helpers, and cross-module APIs.
- Important symbols: `struct intel_gvt_device_info`, `intel_vgpu`, `intel_gvt`, `intel_vgpu_submission`, `intel_vgpu_display`, `intel_vgpu_gtt`, `intel_gvt_firmware`; GM/aperture/hidden-range macros; virtual register accessors `vgpu_vreg*`; GPA helpers `intel_gvt_read_gpa()` / `intel_gvt_write_gpa()`; MMIO attribute flags `F_*`.
- Dependencies: pulls in many subsystem headers from this directory (`edid.h`, `execlist.h`, `fb_decoder.h`, `gtt.h`, scheduler/MMIO/display support) plus VFIO, mdev, KVM page tracking, and i915 GT/display headers.
- Integration role: central contract tying the visible files together. `edid.c`, `execlist.c`, `fb_decoder.c`, `firmware.c`, and `gtt.c` all operate on fields declared here.
- Risks: this header is dense and highly coupled; macros such as `vgpu_gmadr_is_*`, `vgpu_vreg*`, and BAR/config helpers are convenient but make aliasing and offset assumptions implicit. Many subsystems share `intel_vgpu`, so state interactions can be subtle.
- Study notes: use this as the map of ownership: display state under `vgpu->display`, submission state under `vgpu->submission`, memory virtualization under `vgpu->gtt`, and device-global policy/state under `gvt`.
