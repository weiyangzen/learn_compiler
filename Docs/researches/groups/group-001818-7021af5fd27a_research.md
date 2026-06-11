## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_sched.c`
- Purpose: implements the V3D-side `drm_sched` backend for all queue types (`BIN`, `RENDER`, `TFU`, `CSD`, `CACHE_CLEAN`, `CPU`), plus per-queue job execution, timeout handling, stats accounting, and scheduler lifecycle.
- Important symbols: `to_*_job()` container helpers; `v3d_stats_alloc/release`, `v3d_job_start_stats`, `v3d_job_update_stats`; run callbacks such as `v3d_bin_job_run`, `v3d_render_job_run`, `v3d_tfu_job_run`, `v3d_csd_job_run`, `v3d_cpu_job_run`; timeout path `v3d_gpu_reset_for_timeout`; backend tables `v3d_*_sched_ops`; `v3d_sched_init/fini`.
- Dependencies/configuration: uses DRM scheduler/fence APIs, syncobjs, queue state in `struct v3d_dev`, MMIO register macros from `v3d_regs.h`, tracepoints from `v3d_trace.h`, perfmon helpers, BO CPU mappings, and `v3d_has_csd()` / V3D version checks.
- Integration role: this is the execution layer beneath the submit ioctls; jobs prepared in `v3d_submit.c` are armed here, hardware registers are programmed here, and completion/reset behavior feeds driver-visible fences, perfmon switching, and sysfs stats.
- Risks: many paths touch mapped BO memory directly with offsets from job arguments; timeout recovery stops and restarts all schedulers globally; several CPU-query helpers assume BO layout/count conventions established elsewhere; cache/perfmon switching correctness depends on queue serialization and reference handling.
- Study notes: CPU jobs are synchronous and return `NULL` fences; indirect CSD rewrites both dispatch cfg registers and optionally uniform data; CSD batch count has a version-specific off-by-one rule for V3D 7.1.6+; stats updates use seqcount plus `preempt_disable()` around paired client/global writes.

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_submit.c`
- Purpose: ioctl-side submission and job construction for CL, TFU, CSD, and CPU work, including BO lookup, reservation locking, syncobj dependency parsing, job dependency chains, and out-fence publication.
- Important symbols: `v3d_lock_bo_reservations`, `v3d_lookup_bos`, `v3d_job_init`, `v3d_push_job`, `v3d_attach_fences_and_unlock_reservation`; ioctl entrypoints `v3d_submit_cl_ioctl`, `v3d_submit_tfu_ioctl`, `v3d_submit_csd_ioctl`, `v3d_submit_cpu_ioctl`; extension parsing via `v3d_get_extensions`.
- Dependencies/configuration: relies on DRM GEM lookup/locking, DRM scheduler dependency APIs, syncobj APIs, per-file scheduler entities, job types/queues defined in V3D headers, and user ABI structs like `drm_v3d_submit_*` and `drm_v3d_extension`.
- Integration role: bridges userspace ABI to the scheduler backend in `v3d_sched.c`; it allocates concrete job objects, wires dependencies like `bin -> render -> cache_clean` or `cpu -> csd -> clean`, and attaches finished fences back to BO reservations and syncobjs.
- Risks: extension parsing is stateful and mixes multiple optional features; error unwinding is intricate, especially for multisync and indirect-CSD subjobs; some cleanup paths free raw query arrays after `v3d_job_cleanup`, so the ownership contract is worth checking carefully when extending job types.
- Study notes: multisync support keys off `DRM_V3D_EXT_ID_MULTI_SYNC`; CPU jobs are extension-driven and validated against `cpu_job_bo_handle_count[]`; indirect CSD CPU submission pre-creates actual GPU CSD and cache-clean jobs, then publishes the final sync on the clean job rather than the CPU prepass.

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_sysfs.c`
- Purpose: exposes queue runtime statistics through a sysfs attribute `gpu_stats`.
- Important symbols: `gpu_stats_show`, `DEVICE_ATTR_RO(gpu_stats)`, attribute group `v3d_sysfs_attr_group`, init/destroy helpers `v3d_sysfs_init` and `v3d_sysfs_destroy`.
- Dependencies/configuration: uses `local_clock()` for the read timestamp, `v3d_get_stats()` to snapshot seqcount-protected queue stats, and `v3d_queue_to_string()` plus `V3D_MAX_QUEUES` for iteration.
- Integration role: user-visible observability surface for the stats maintained in `v3d_sched.c`; each line reports queue name, sample timestamp, jobs completed, and accumulated runtime.
- Risks: sysfs output is a sampled view, not atomic across all queues; meaning of timestamp/runtime is raw nanoseconds from `local_clock()`, so interpretation is driver-internal rather than wall-clock.
- Study notes: output format is tab-separated with a header row; only read-only exposure is implemented here.

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_trace.h`
- Purpose: defines V3D tracepoints for submit ioctls, hardware submission, IRQ completion, CPU jobs, cache cleaning, and reset events.
- Important symbols: `TRACE_EVENT` blocks for `v3d_submit_cl_ioctl`, `v3d_submit_cl`, `v3d_*_irq`, `v3d_submit_tfu_ioctl`, `v3d_submit_tfu`, `v3d_submit_csd_ioctl`, `v3d_submit_csd`, `v3d_submit_cpu_ioctl`, `v3d_cpu_job_begin/end`, `v3d_cache_clean_begin/end`, `v3d_reset_begin/end`.
- Dependencies/configuration: standard Linux tracepoint machinery (`tracepoint.h`, `define_trace.h`), `TRACE_SYSTEM v3d`, and enum/type visibility from included headers.
- Integration role: instrumentation layer used by scheduling and submit paths for debugging/performance analysis without changing core control flow.
- Risks: trace field layouts become tooling ABI in practice; enum-backed fields like `enum v3d_cpu_job_type` should stay stable enough for consumers.
- Study notes: device identity is consistently recorded as `dev->primary->index`; `TRACE_INCLUDE_PATH .` and `TRACE_INCLUDE_FILE v3d_trace` are set for out-of-line generation.

## `sources/bpf-next/drivers/gpu/drm/v3d/v3d_trace_points.c`
- Purpose: instantiates the tracepoints declared in `v3d_trace.h`.
- Important symbols: `CREATE_TRACE_POINTS` and guarded include of `v3d_trace.h`.
- Dependencies/configuration: depends entirely on the trace header; `#ifndef __CHECKER__` avoids sparse/checker issues.
- Integration role: build-time companion translation unit required so the trace events have concrete definitions.
- Risks: minimal; if omitted from the build, all `trace_v3d_*` callsites would fail to link.
- Study notes: pure trace plumbing, no runtime logic.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/Kconfig`
- Purpose: Kconfig entry for the VirtualBox DRM driver.
- Important symbols/configuration: `config DRM_VBOXVIDEO`, `tristate`, dependencies on `DRM && X86 && PCI`, and selected helpers `DRM_CLIENT_SELECTION`, `DRM_KMS_HELPER`, `DRM_VRAM_HELPER`, `DRM_TTM`, `DRM_TTM_HELPER`, `GENERIC_ALLOCATOR`.
- Dependencies/configuration: explicitly x86 + PCI bound; pulls in VRAM/TTM helpers rather than GEM DMA.
- Integration role: enables the whole `vboxvideo` module and its helper stack.
- Risks: none in code, but the dependency set makes the driver unavailable on non-x86 builds.
- Study notes: help text recommends building as a module for independent updates.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/Makefile`
- Purpose: object list and final linkage for the `vboxvideo` driver.
- Important symbols/configuration: `vboxvideo-y := hgsmi_base.o modesetting.o vbva_base.o vbox_drv.o vbox_hgsmi.o vbox_irq.o vbox_main.o vbox_mode.o vbox_ttm.o`; `obj-$(CONFIG_DRM_VBOXVIDEO) += vboxvideo.o`.
- Dependencies/configuration: build composition shows the split between HGSMI protocol, VBVA transport, mode code, IRQs, and VRAM management.
- Integration role: static build manifest for the module.
- Risks: ordering is mostly irrelevant for modern kernel builds, but missing protocol pieces here would break the driver.
- Study notes: no optional subfeatures are conditionally compiled in this file.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_base.c`
- Purpose: implements core HGSMI guest-to-host commands for reporting flag locations, capabilities, config queries, and cursor shape updates.
- Important symbols: `hgsmi_report_flags_location`, `hgsmi_send_caps_info`, `hgsmi_test_query_conf`, `hgsmi_query_conf`, `hgsmi_update_pointer_shape`.
- Dependencies/configuration: uses HGSMI buffer helpers from `vbox_hgsmi.c`, VBVA/HGSMI request structs and constants from `vboxvideo_guest.h`, `vboxvideo_vbe.h`, `hgsmi_channels.h`, `hgsmi_ch_setup.h`, and VirtualBox error codes from `linux/vbox_err.h`.
- Integration role: protocol layer used by mode setup, hotplug handling, and cursor upload paths; it translates driver operations into guest-heap HGSMI messages.
- Risks: cursor upload size calculation is subtle and intentionally preserves a legacy extra 4 bytes; host result handling maps multiple VirtualBox status codes into Linux errno with limited granularity.
- Study notes: commands are synchronous in style: allocate HGSMI buffer, populate, submit, read back status/fields, free.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_ch_setup.h`
- Purpose: setup-channel constants and structures for host-flag location reporting and shared host flags layout.
- Important symbols: `HGSMI_CC_HOST_FLAGS_LOCATION`, `struct hgsmi_buffer_location`, host flag bits `HGSMIHOSTFLAGS_*`, `struct hgsmi_host_flags`.
- Dependencies/configuration: shared between low-level HGSMI setup and higher-level IRQ logic.
- Integration role: defines the ABI for the guest heap tail area where the host posts flags such as IRQ, VSYNC, hotplug, and cursor-capability events.
- Risks: packed structs and fixed bit meanings are protocol ABI; changes would need host compatibility.
- Study notes: `HOST_FLAGS_OFFSET` in `vbox_drv.h` points into the reserved guest-heap space for this structure.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_channels.h`
- Purpose: declares HGSMI channel numeric IDs.
- Important symbols: `HGSMI_CH_HGSMI`, `HGSMI_CH_VBVA`, seamless/OpenGL channels, and string-mapped range `HGSMI_CH_STRING_FIRST..LAST`.
- Dependencies/configuration: consumed by HGSMI command constructors across the driver.
- Integration role: channel routing metadata for host command dispatch.
- Risks: protocol ABI only; code here is declarative.
- Study notes: `HGSMI_CH_VBVA` is the dominant channel used in this subset.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/hgsmi_defs.h`
- Purpose: shared HGSMI framing definitions for buffer headers, tails, sequence flags, and channel table sizing.
- Important symbols: `HGSMI_BUFFER_HEADER_F_SEQ_*`, `struct hgsmi_buffer_header`, `struct hgsmi_buffer_tail`, `HGSMI_NUMBER_OF_CHANNELS`.
- Dependencies/configuration: used directly by `vbox_hgsmi.c` when allocating guest-heap command buffers and computing checksums.
- Integration role: binary wire format for all HGSMI messages.
- Risks: packed layout and checksum input fields are ABI-critical; offset-sensitive hashing means even small structure changes would break host parsing.
- Study notes: this subset only uses single-buffer commands, but the header format supports multi-buffer sequences.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/modesetting.c`
- Purpose: HGSMI helpers for screen info updates, input mapping updates, and retrieval of mode hints from the host.
- Important symbols: `hgsmi_process_display_info`, `hgsmi_update_input_mapping`, `hgsmi_get_mode_hints`.
- Dependencies/configuration: uses HGSMI buffer helpers, VBVA request structs/IDs, and the VBVA channel constant.
- Integration role: lower-level transport used by `vbox_mode.c` and `vbox_irq.c` to publish modes and consume host hints.
- Risks: `hgsmi_get_mode_hints` trusts host-returned payload sizing relative to caller-provided `screens`; failures collapse to generic `-EIO`.
- Study notes: display-info updates are fire-and-forget; mode-hint query is synchronous and copies returned hint structs out of the HGSMI buffer.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.c`
- Purpose: top-level PCI/DRM driver registration, probe/remove/shutdown, and PM hooks for `vboxvideo`.
- Important symbols: module parameter `vbox_modeset`; `pciidlist`; `vbox_pci_probe/remove/shutdown`; PM callbacks `vbox_pm_suspend/resume/freeze/thaw/poweroff`; DRM driver struct `driver`; PCI driver `vbox_pci_driver`.
- Dependencies/configuration: uses DRM managed device allocation, fbdev TTM helpers, atomic shutdown helpers, and internal init stages `vbox_hw_init`, `vbox_mm_init`, `vbox_mode_init`, `vbox_irq_init`.
- Integration role: orchestrates driver bring-up and teardown; all subsystem-specific code hangs off this file’s probe sequence.
- Risks: error path ordering matters because `vbox_mm_init` and `vbox_mode_init` are not fully symmetric in cleanup labels; PM resume only re-enables PCI and resumes mode config, so hardware state restoration relies on deeper helpers.
- Study notes: probe rejects unsupported hosts early via `vbox_check_supported(VBE_DISPI_ID_HGSMI)` and removes conflicting apertures before DRM allocation.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_drv.h`
- Purpose: central private-header for `vboxvideo` types, constants, helper prototypes, and small inline I/O helpers.
- Important symbols: driver version/name macros; VRAM/guest-heap layout macros like `GUEST_HEAP_OFFSET`, `HOST_FLAGS_OFFSET`; `struct vbox_private`, `struct vbox_connector`, `struct vbox_crtc`, `struct vbox_encoder`; `to_vbox_*` helpers; prototype declarations.
- Dependencies/configuration: includes DRM encoder/GEM VRAM headers plus protocol headers `vboxvideo_guest.h`, `vboxvideo_vbe.h`, `hgsmi_ch_setup.h`.
- Integration role: shared state contract across all VirtualBox DRM source files.
- Risks: layout macros directly drive mapping and host-flag addressing, so mismatches with host expectations would be severe.
- Study notes: `vbox_private` tracks both guest-heap/VBVA transport state and KMS-facing state like cached mode hints and cursor image data.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_hgsmi.c`
- Purpose: implements generic HGSMI buffer allocation, checksum generation, freeing, and submission.
- Important symbols: hashing helpers `hgsmi_hash_process`, `hgsmi_hash_end`; `hgsmi_checksum`; public API `hgsmi_buffer_alloc`, `hgsmi_buffer_free`, `hgsmi_buffer_submit`.
- Dependencies/configuration: uses `gen_pool_dma_alloc`, `gen_pool_free`, `gen_pool_virt_to_phys`, HGSMI framing from `hgsmi_defs.h`, and guest/host I/O port constant `VGA_PORT_HGSMI_GUEST`.
- Integration role: transport substrate for every higher-level HGSMI/VBVA request in this driver.
- Risks: checksum covers offset + header + first 4 bytes of tail exactly; submission assumes the host consumes the buffer synchronously enough that only a compiler barrier `mb()` is needed after `outl`.
- Study notes: returned pointer is payload start, not header start; callers must free via `hgsmi_buffer_free`, which reconstructs the header address.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_irq.c`
- Purpose: host-flag IRQ handling and hotplug/mode-hint update workflow.
- Important symbols: `vbox_irq_handler`, `vbox_update_mode_hints`, `validate_or_set_position_hints`, `vbox_hotplug_worker`, `vbox_irq_init/fini`, `vbox_report_hotplug`.
- Dependencies/configuration: reads host flags from guest heap using `HOST_FLAGS_OFFSET`; uses HGSMI mode-hint and display-info helpers; interacts with DRM connector iteration and hotplug event helpers.
- Integration role: receives host notifications, refreshes cached mode hints and connector state, and raises DRM hotplug events.
- Risks: code explicitly works around a historical host bug where hotplug/cursor capability flags are never cleared; hint validation masks width/height with `0x8fff`, a detail worth tracing to host ABI semantics.
- Study notes: mode hints are pulled under `connection_mutex`; when connector disconnected state changes, the driver proactively sends `VBVA_INFO_SCREEN` back to the host.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_main.c`
- Purpose: hardware/transport initialization beyond PCI setup: capabilities reporting, VBVA acceleration setup, host feature probing, and overall HW init/fini.
- Important symbols: `vbox_report_caps`, `vbox_accel_init/fini`, `have_hgsmi_mode_hints`, `vbox_check_supported`, `vbox_hw_init`, `vbox_hw_fini`.
- Dependencies/configuration: uses VBE I/O registers, HGSMI query helpers, VBVA buffer setup/enable APIs, guest heap mapping constants, and `pcim_iomap_range`.
- Integration role: prepares the HGSMI guest heap, queries host configuration, sizes screen count, allocates per-CRTC VBVA buffers, and enables acceleration before KMS objects are created.
- Risks: driver hard-fails if modern mode-hint support is absent; available VRAM is manually reduced for guest heap and per-screen VBVA buffers, so accounting bugs would misplace framebuffers/transport regions.
- Study notes: capability reporting is sent twice because `VIDEO_MODE_HINTS` must be advertised separately according to the comment.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_mode.c`
- Purpose: KMS object creation and atomic update logic for VirtualBox CRTCs, connectors, primary planes, and optional hardware cursor planes.
- Important symbols: `vbox_do_modeset`, `vbox_set_view`, `vbox_set_up_input_mapping`, `vbox_crtc_set_base_and_mode`; plane helpers `vbox_primary_atomic_*`, `vbox_cursor_atomic_*`; object init helpers `vbox_create_plane`, `vbox_crtc_init`, `vbox_encoder_init`, `vbox_connector_init`; `vbox_mode_init/fini`.
- Dependencies/configuration: heavily uses DRM atomic helpers, GEM VRAM/shadow plane helpers, EDID helpers, HGSMI display/input/cursor commands, VBVA dirty-rectangle transport, and VBE register programming for CRTC 0 compatibility.
- Integration role: this is the display-facing half of the driver; it maps DRM state transitions to host-visible screen/view configuration and incremental framebuffer updates.
- Risks: mode programming spans both legacy VBE registers and HGSMI messages; input-mapping behavior depends on detecting whether all CRTCs share one framebuffer; cursor upload builds a synthetic mask from alpha and assumes a host ABI threshold `> 0xf0000000`.
- Study notes: dirty rectangles are sent through per-CRTC VBVA buffers in `vbox_primary_atomic_update`; cursor moves are ignored unless the sprite image changes; generated EDID encodes the preferred mode and a mode-derived serial number.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbox_ttm.c`
- Purpose: initializes VRAM memory management using DRM VRAM helpers.
- Important symbols: `vbox_mm_init`.
- Dependencies/configuration: reads BAR0 base/size from PCI, installs WC mapping with `devm_arch_phys_wc_add`, then calls `drmm_vram_helper_init`.
- Integration role: provides framebuffer/BO allocation backing for the KMS layer after `vbox_hw_init` establishes the usable VRAM size.
- Risks: comments note WC setup failures are tolerated only indirectly; real fatal path is VRAM helper init.
- Study notes: helper is sized with `vbox->available_vram_size`, which already excludes guest-heap and VBVA reservations.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo.h`
- Purpose: large protocol header for VirtualBox video/VBVA shared-memory ABI.
- Important symbols: VRAM layout commentary; `struct vbva_cmd_hdr`, `struct vbva_buffer`, `struct vbva_record`; command IDs like `VBVA_QUERY_CONF32`, `VBVA_INFO_SCREEN`, `VBVA_ENABLE`, `VBVA_QUERY_MODE_HINTS`; config indices `VBOX_VBVA_CONF32_*`; protocol structs for views, screens, enable, cursor shape, caps, mode hints, input mapping, cursor position.
- Dependencies/configuration: shared by nearly every VirtualBox graphics source file.
- Integration role: defines the binary formats used over HGSMI and in mapped VBVA buffers.
- Risks: many packed structs and magic values are guest/host ABI; comments document compatibility constraints such as mode-hint struct extensibility and ring-buffer behavior.
- Study notes: `VBVA_ADAPTER_INFORMATION_SIZE` and `VBVA_MIN_BUFFER_SIZE` are both 64 KiB here; cursor shape format includes AND mask plus XOR/ARGB payload.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_guest.h`
- Purpose: guest-side public header for VBVA/HGSMI helper interfaces and per-screen VBVA buffer context.
- Important symbols: `struct vbva_buf_ctx`; prototypes for `hgsmi_*`, `vbva_*`, and display/input-mode helpers.
- Dependencies/configuration: includes `genalloc.h` and `vboxvideo.h`.
- Integration role: thin interface boundary between higher-level mode/IRQ code and low-level HGSMI/VBVA transport implementations.
- Risks: no logic here; correctness depends on consistent use of `vbva_buf_ctx` fields across transport code.
- Study notes: `vbva_buf_ctx` tracks ring-buffer offset/length, overflow state, current record, and mapped `struct vbva_buffer *`.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vboxvideo_vbe.h`
- Purpose: VBE/VBox port and register constants for legacy mode programming and HGSMI/VBVA I/O.
- Important symbols: `VBE_DISPI_IOPORT_INDEX/DATA`, register indices `VBE_DISPI_INDEX_*`, interface IDs `VBE_DISPI_ID_HGSMI`, `VBE_DISPI_ID_ANYX`, and HGSMI ports `VGA_PORT_HGSMI_HOST/GUEST`.
- Dependencies/configuration: used in hardware probing, fallback modesetting, and HGSMI submission/IRQ acknowledgment.
- Integration role: hardware-facing constant definitions bridging the DRM driver to the emulated adapter interface.
- Risks: pure ABI constants; misuse would break host communication.
- Study notes: `VBE_DISPI_MAX_XRES/YRES` are both 16384 in this header.

## `sources/bpf-next/drivers/gpu/drm/vboxvideo/vbva_base.c`
- Purpose: implements the VBVA ring-buffer transport used for dirty-rectangle and related host commands.
- Important symbols: `vbva_write`, `vbva_enable/disable`, `vbva_buffer_begin_update`, `vbva_buffer_end_update`, `vbva_setup_buffer_context`; internal helpers `vbva_buffer_available`, `vbva_buffer_place_data_at`, `vbva_buffer_flush`, `vbva_inform_host`.
- Dependencies/configuration: uses VBVA buffer layout from `vboxvideo.h`, HGSMI buffer helpers, and VBVA command IDs/channel constants.
- Integration role: acceleration path beneath `vbox_mode.c`; higher layers call begin/write/end around rectangle headers, and this code manages record queueing and wraparound inside shared VRAM.
- Risks: ring-buffer correctness depends on host updating `data_offset`; overflow handling is conservative and may drop updates if threshold logic is hit; begin/end pairing is required.
- Study notes: enable/disable is itself an HGSMI command; when overflow or queue exhaustion occurs, code flushes and retries before failing.

## `sources/bpf-next/drivers/gpu/drm/vc4/Kconfig`
- Purpose: Kconfig entries for the VC4 DRM driver, optional HDMI CEC support, and KUnit tests.
- Important symbols/configuration: `config DRM_VC4`, `DRM_VC4_HDMI_CEC`, `DRM_VC4_KUNIT_TEST`; dependency set includes BCM/Raspberry Pi firmware, DRM, audio, clocks, PM; selects many DRM display helpers and `DRM_EXEC`.
- Dependencies/configuration: KUnit tests require both `DRM_VC4` and `KUNIT`; CEC helper support is optional.
- Integration role: controls core driver build and test coverage for the VC4 stack.
- Risks: firmware dependency note is explicit: display setup can be clobbered unless `avoid_warnings=2` is present.
- Study notes: KUnit tests are framed as developer-only and default on under `KUNIT_ALL_TESTS`.

## `sources/bpf-next/drivers/gpu/drm/vc4/Makefile`
- Purpose: build manifest for core VC4 driver objects and optional KUnit/debugfs pieces.
- Important symbols/configuration: `vc4-y` core object list, conditional `vc4-$(CONFIG_DRM_VC4_KUNIT_TEST)` test objects, `vc4-$(CONFIG_DEBUG_FS) += vc4_debugfs.o`, `obj-$(CONFIG_DRM_VC4) += vc4.o`.
- Dependencies/configuration: exposes that test code is linked into the same module when enabled.
- Integration role: build-time composition of VC4 display/rendering code plus test helpers.
- Risks: none in logic; useful for locating where test scaffolding enters the module.
- Study notes: object list is explicitly kept sorted.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.c`
- Purpose: constructs synthetic VC4/VC5 DRM device topologies for KUnit tests.
- Important symbols: mock descriptor structs/macros (`VC4_MOCK_*`), static topology descriptors `vc4_mock` and `vc5_mock`, builders `__build_one_pipe`, `__build_mock`, device factory `__mock_device`, public wrappers `vc4_mock_device`, `vc5_mock_device`.
- Dependencies/configuration: depends on `vc4_mock.h`, KUnit DRM helper allocators, internal VC4 CRTCs/output descriptors such as `bcm2835_pv0_data`, `bcm2711_pv*`, `bcm2835_txp_data`, and `vc4_kms_load`.
- Integration role: reusable test fixture that fabricates realistic encoder/connector/CRTC graphs without real hardware.
- Risks: topology descriptors hard-code expected pipe/output combinations; if production topology tables change, tests must be kept in sync.
- Study notes: devices are actually registered with DRM and unregistered through a KUnit action wrapper, giving tests a more complete atomic/KMS environment.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock.h`
- Purpose: shared declarations for VC4 KUnit mock objects and helper utilities.
- Important symbols: `vc4_find_crtc_for_encoder`, `struct vc4_dummy_crtc`, `struct vc4_dummy_output`, `encoder_to_vc4_dummy_output`, prototypes for dummy plane/output/CRTC builders and atomic add/del helpers.
- Dependencies/configuration: includes `../vc4_drv.h` and KUnit macros in inline helper.
- Integration role: interface layer between test cases and mock fixture implementation files.
- Risks: inline `vc4_find_crtc_for_encoder` asserts that an encoder maps to exactly one CRTC in mock setups.
- Study notes: helpers return plain DRM objects or thin wrappers around VC4-specific structs.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_crtc.c`
- Purpose: creates dummy VC4 CRTCs backed by real VC4 atomic-check/state functions for tests.
- Important symbols: `vc4_dummy_crtc_helper_funcs`, `vc4_dummy_crtc_funcs`, `vc4_mock_pv`.
- Dependencies/configuration: uses core VC4 functions `vc4_crtc_atomic_check`, `vc4_crtc_destroy_state`, `vc4_crtc_duplicate_state`, `vc4_crtc_reset`, and internal initializer `__vc4_crtc_init`.
- Integration role: lets KUnit exercise actual VC4 CRTC state logic while skipping hardware init.
- Risks: tightly coupled to internal VC4 init signatures; changes in `__vc4_crtc_init` or state ops will ripple into tests.
- Study notes: memory is `drmm_kzalloc`-managed under the mock DRM device.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_output.c`
- Purpose: creates dummy encoders/connectors and provides atomic helpers to enable or disable outputs in a test atomic state.
- Important symbols: `vc4_dummy_output`, `vc4_mock_atomic_add_output`, `vc4_mock_atomic_del_output`, `default_mode`.
- Dependencies/configuration: uses DRM atomic state helpers, connector/encoder init helpers, and `vc4_find_encoder_by_type` plus `vc4_find_crtc_for_encoder`.
- Integration role: convenient test-side API to express “enable output X” without hand-writing connector/CRTC state assembly.
- Risks: default mode is fixed to a simple 640x480 mode, so tests using these helpers are about routing/resource assignment rather than mode timing variety.
- Study notes: add-output sets both connector->crtc binding and `crtc_state->active`; delete-output clears mode and detaches connector.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_mock_plane.c`
- Purpose: provides a minimal primary-plane creator for KUnit mock devices.
- Important symbols: `vc4_dummy_plane`.
- Dependencies/configuration: uses `drm_kunit_helper_create_primary_plane`.
- Integration role: simple building block consumed by mock CRTC construction.
- Risks: intentionally only supports `DRM_PLANE_TYPE_PRIMARY`, enforced by `KUNIT_ASSERT_EQ`.
- Study notes: no VC4-specific plane logic is modeled here.

## `sources/bpf-next/drivers/gpu/drm/vc4/tests/vc4_test_pv_muxing.c`
- Purpose: KUnit coverage for VC4/VC5 pixel-valve to HVS FIFO channel assignment rules, invalid combinations, and specific regression scenarios.
- Important symbols: helpers `check_fifo_conflict`, `check_*_encoder_constraints`, `get_vc4_crtc_state_for_encoder`, `check_channel_for_encoder`; parameter descriptors/macros `PV_MUXING_TEST`, `VC4_PV_MUXING_TEST`, `VC5_PV_MUXING_TEST`; test cases `drm_vc4_test_pv_muxing`, `drm_vc4_test_pv_muxing_invalid`, and VC5 bug regressions near file end.
- Dependencies/configuration: depends on mock-device infrastructure, core VC4 HVS/CRTC state accessors like `vc4_hvs_get_new_global_state`, and KUnit parameter generation macros.
- Integration role: validates the atomic routing policy used by the real driver, especially constraints on how many outputs can be active and which channel each encoder type may occupy.
- Risks: tests encode large hand-maintained valid/invalid combination tables; if routing policy intentionally changes, the parameter sets will need broad updates.
- Study notes: regression tests specifically target prior bugs around subsequent CRTC enable, stable FIFO assignment when disabling a lower-index channel, and avoiding unrelated CRTC state pull-in.

## `sources/bpf-next/drivers/gpu/drm/vc4/vc4_bo.c`
- Purpose: VC4 GEM/BO implementation for contiguous DMA-backed memory, including BO creation, caching, purgeable userspace BO support, labeling/stats, mmap/export behavior, and related ioctls.
- Important symbols: label machinery `bo_type_names`, `vc4_get_user_label`, `vc4_bo_set_label`; cache/purge functions `vc4_bo_cache_purge`, `vc4_bo_get_from_cache`, `vc4_bo_userspace_cache_purge`, `vc4_free_object`; allocation APIs `vc4_create_object`, `vc4_bo_create`, `vc4_bo_dumb_create`; usecount/madv APIs `vc4_bo_inc_usecnt`, `vc4_bo_dec_usecnt`; ioctls `vc4_create_bo_ioctl`, `vc4_mmap_bo_ioctl`, `vc4_create_shader_bo_ioctl`, `vc4_set_tiling_ioctl`, `vc4_get_tiling_ioctl`, `vc4_label_bo_ioctl`; init `vc4_bo_cache_init`.
- Dependencies/configuration: built for `vc4->gen <= VC4_GEN_4` only in this file; relies on GEM DMA helpers, VMA APIs, DMA-BUF export, shader validation, debugfs, timers/workqueues, and VC4-specific BO fields like `validated_shader`, `madv`, `usecnt`, `t_format`.
- Integration role: central memory-management layer for V3D/scanout BOs on VC4, exposing user ABI for BO create/mmap/label/tiling and providing caching to hide expensive contiguous DMA allocation.
- Risks: cache/purge state machine is subtle, combining object refcount, separate `usecnt`, `madv` state, and purgeable-list membership; shader BOs have extra validation and mmap/export restrictions; generation guards imply this code is not reusable for VC5+ without adjacent support.
- Study notes: freeing prefers kernel BO cache, then falls back to real destruction; DMA pressure first purges kernel cache, then userspace purgeable cache; purged BOs fault with `SIGBUS`; exported BOs are effectively made unpurgeable because export holds content-live semantics.
