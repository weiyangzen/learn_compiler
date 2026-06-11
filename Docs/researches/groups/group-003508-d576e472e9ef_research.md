## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.c`
- Purpose: main VirtualBox guest core runtime for host communication, session lifecycle, ioctl dispatch, event/capability tracking, heartbeat, balloon handling, and IRQ-side event demux.
- Important symbols: `vbg_core_init/exit`, `vbg_core_ioctl`, `vbg_core_isr`, `vbg_core_open_session/close_session`; helper state machines around `event_filter_tracker`, `set_guest_caps_tracker`, `pending_events`, `mem_balloon`, and heartbeat timer.
- Dependencies: relies heavily on `vbg_req_alloc/free/perform`, HGCM helpers from `vboxguest_utils.c`, protocol structs/constants from `vmmdev.h`, and device/session types from `vboxguest_core.h`.
- Integration role: sits between Linux-facing frontends (`vboxguest_linux.c`) and the VirtualBox VMMDev ABI; preallocates request buffers used in hot paths/IRQ/workqueue paths and translates VBox status codes into Linux errno for ioctl consumers.
- Risks: teardown does not visibly cancel `mem_balloon.work` in `vbg_core_exit`, so balloon work could race device removal/freeing of preallocated requests; many host interactions intentionally tolerate partial failure, which preserves bootability but can leave degraded state; capability/event updates rely on mixed mutex/spinlock discipline that is correct only if callers respect comments.
- Study notes: ioctl handling is split into fixed-size and variable-size requests, with explicit validation of sizes, client IDs, and HGCM parameter types; session-scoped filters/capabilities are reference-counted per bit via `vbg_track_bit_usage`; IRQ path consumes `ACKNOWLEDGE_EVENTS`, handles HGCM and balloon internally, and pushes remaining events into `pending_events` for waiters.

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_core.h`
- Purpose: shared internal definitions for the vboxguest driver core, including device/session state and private helper prototypes.
- Important symbols: `struct vbg_dev`, `struct vbg_session`, `struct vbg_mem_balloon`, `struct vbg_bit_usage_tracker`; compatibility ioctl defines `VBG_IOCTL_VMMDEV_REQUEST_BIG_ALT` and `VBG_IOCTL_LOG_ALT`.
- Dependencies: includes Linux driver/input/misc/wait/workqueue headers plus exported UAPI/protocol headers `linux/vboxguest.h` and local `vmmdev.h`.
- Integration role: defines the lock/state layout that coordinates PCI probe code, ioctl/session code, HGCM utilities, ISR, and mouse/input support.
- Risks: comments document lock ownership, but no type-level enforcement exists; `vbg_session.cancel_waiters` is protected by `event_spinlock`, while other session fields are under `session_mutex`, so readers need to track lock domains carefully.
- Study notes: header exposes only a narrow API outward (`vbg_core_*`, ISR, mouse callback) and keeps request/HGCM helpers as private cross-file interfaces.

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_linux.c`
- Purpose: Linux-specific VirtualBox guest PCI driver plus misc char devices and input device integration.
- Important symbols: `vbg_pci_probe/remove`, `vbg_misc_device_ioctl`, `vbg_misc_device_open`, `vbg_misc_device_user_open`, `vbg_linux_mouse_event`, `vbg_get_gdev/vbg_put_gdev`.
- Dependencies: PCI core, miscdevice layer, input subsystem, and `vboxguest_core.h`; uses `vbg_core_init`, `vbg_core_ioctl`, and `vbg_core_isr`.
- Integration role: binds the VirtualBox PCI VMMDev (`vendor 0x80ee`, `device 0xcafe`), validates and maps MMIO/IO resources, registers `/dev/vboxguest` and `/dev/vboxuser`, and exposes host metadata via sysfs attributes.
- Risks: `vbg_misc_device_ioctl` trusts the user-provided header enough to size allocations before deeper command validation, so correctness depends on downstream size checks; the global `vbg_gdev` singleton means multiple VMMDev instances are rejected.
- Study notes: requestor flags are derived from uid/group and differ for the user-open device node via `VMMDEV_REQUESTOR_USER_DEVICE`; VMMDEV request ioctls are specially allocated with `vbg_req_alloc` so buffers stay below 4G physical space.

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_utils.c`
- Purpose: low-level VMMDev request allocation/submission, HGCM connect/disconnect/call plumbing, debug logging, and VBox-status-to-errno translation.
- Important symbols: `vbg_req_alloc/free/perform`, `vbg_hgcm_connect`, `vbg_hgcm_disconnect`, `vbg_hgcm_call`, `vbg_hgcm_call32`, `vbg_status_code_to_errno`; logging macros generate `vbg_info/warn/err/debug`.
- Dependencies: direct port I/O via `outl/outb`, DMA32 page allocation, user-copy helpers, vmalloc/page translation helpers, and ABI structs from `vmmdev.h`.
- Integration role: provides the transport substrate used everywhere else in vboxguest; HGCM code converts user/kernel linear buffers into host page lists and handles async completion/cancellation.
- Risks: `vbg_hgcm_call32` copy-back loop indexes `parm64[i]` while also incrementing `parm64`, which appears to skew accesses and can read past the converted array; cancellation fallback can intentionally leak a request if timeout and cancel both fail; `vbg_req_perform` assumes the request buffer is directly translatable by `virt_to_phys`.
- Study notes: HGCM preprocessing distinguishes user linear buffers, kernel linear buffers, and scalar params; page-list offsets are appended into the request body; async HGCM waits on `hgcm_wq` and may convert timeout/interrupt into guest-side cancellation.

## `sources/bpf-next/drivers/virt/vboxguest/vboxguest_version.h`
- Purpose: embeds the guest additions version reported to the host.
- Important symbols: `VBG_VERSION_MAJOR/MINOR/BUILD`, `VBG_SVN_REV`, `VBG_VERSION_STRING`.
- Dependencies: consumed by `vbg_report_guest_info()` in `vboxguest_core.c`.
- Integration role: host-visible compatibility/version metadata, not just local build decoration.
- Risks: comments explicitly say this must stay synced with upstream VirtualBox versioning when features are ported; stale values could misrepresent guest capability level.
- Study notes: current visible values are `6.0.0`, build `0`, revision `127566`.

## `sources/bpf-next/drivers/virt/vboxguest/vmmdev.h`
- Purpose: local definition of the VirtualBox VMMDev protocol ABI used by this driver.
- Important symbols: `struct vmmdev_memory`, `struct vmmdev_request_header`, event bits (`VMMDEV_EVENT_*`), capability bits (`VMMDEV_GUEST_SUPPORTS_*`), mouse flags, request structs (`vmmdev_mask`, `vmmdev_guest_info*`, `vmmdev_memballoon_*`, `vmmdev_heartbeat`, `vmmdev_hgcm_*`), and protocol constants like `VMMDEV_MAX_VMMDEVREQ_SIZE`.
- Dependencies: imports `linux/vbox_vmmdev_types.h` and common kernel types; many structs use `VMMDEV_ASSERT_SIZE` to preserve wire layout.
- Integration role: defines the binary contract between guest driver and VirtualBox host, including MMIO layout, port request format, and all request payloads used in the visible code.
- Risks: ABI sensitivity is high; even small field/layout changes would break host communication. Some legacy quirks are documented, such as LE balloon config and duplicated version data in `guest_info2.name`.
- Study notes: this header is the main map for understanding core/request code; event/capability masks are intentionally small fixed bitfields, while HGCM supports both direct scalar params and page-list-backed buffers.

## `sources/bpf-next/drivers/virt/vmgenid.c`
- Purpose: platform driver for VM Generation ID exposure via ACPI or DT, feeding clone/fork events into kernel randomness.
- Important symbols: `struct vmgenid_state`, `vmgenid_notify`, `setup_vmgenid_state`, `vmgenid_add_acpi`, `vmgenid_add_of`, `vmgenid_add`, and the ACPI/OF match tables.
- Dependencies: ACPI notification APIs, `devm_memremap` / platform resource mapping, IRQ handling, and randomness helpers `add_device_randomness` / `add_vmfork_randomness`.
- Integration role: watches a hypervisor-provided 16-byte generation ID and injects entropy when it changes, helping cloned VMs diverge their random state.
- Risks: driver stores state in `device->driver_data` directly instead of a typed accessor; no explicit remove path is needed because devm-managed resources dominate, but ACPI notify uninstall is also not visible here.
- Study notes: ACPI path expects an `ADDR` method returning a 2-integer package forming a 64-bit physical address; OF path maps resource 0 and uses IRQ 0 for change notifications.

## `sources/bpf-next/drivers/virtio/Kconfig`
- Purpose: build-time configuration menu for the virtio core and a set of virtio transport/device drivers.
- Important symbols/configuration: `VIRTIO`, `VIRTIO_PCI`, `VIRTIO_MMIO`, `VIRTIO_BALLOON`, `VIRTIO_INPUT`, `VIRTIO_MEM`, `VIRTIO_DMA_SHARED_BUFFER`, `VIRTIO_DEBUG`, `VIRTIO_RTC`, and related suboptions like `VIRTIO_PCI_LEGACY`, `VIRTIO_RTC_PTP`, `VIRTIO_HARDEN_NOTIFICATION`.
- Dependencies: selects core pieces (`VIRTIO`, `VIRTIO_PCI_LIB`, `BALLOON`, `PAGE_REPORTING`) and constrains architecture/subsystem prerequisites.
- Integration role: controls which source files in `drivers/virtio` build and which protocol/feature paths are compiled in.
- Risks: some options alter behavior substantially rather than merely enabling code, e.g. `VIRTIO_HARDEN_NOTIFICATION` changes reset/notification safety semantics and is marked experimental/broken; `VIRTIO_PCI_LEGACY` preserves transitional-device support.
- Study notes: this subset mixes transport options, core debug knobs, and individual virtio device drivers, with RTC having nested feature exposure options.

## `sources/bpf-next/drivers/virtio/Makefile`
- Purpose: object composition for the virtio subtree.
- Important symbols/configuration: maps Kconfig symbols to objects, especially composite modules `virtio_pci` and `virtio_rtc`.
- Dependencies: mirrors `Kconfig` names exactly, with conditional object lists like `virtio_pci-$(CONFIG_VIRTIO_PCI_LEGACY)` and `virtio_rtc-$(CONFIG_VIRTIO_RTC_PTP)`.
- Integration role: documents which implementation files form each module and shows that `virtio.o` plus `virtio_ring.o` are the base core when `CONFIG_VIRTIO` is enabled.
- Risks: none in logic, but build composition matters for reading call paths; e.g. enabling `VIRTIO_DEBUG` pulls in `virtio_debug.o`, which affects runtime feature filtering.
- Study notes: `virtio_anchor.o` is split from `virtio.o`, which matches the restricted-memory-access indirection seen in the core.

## `sources/bpf-next/drivers/virtio/virtio.c`
- Purpose: core virtio bus implementation: device/driver registration, feature negotiation, config-change delivery, PM reset/restore scaffolding, sysfs, and shutdown behavior.
- Important symbols: `register_virtio_device`, `unregister_virtio_device`, `__register_virtio_driver`, `virtio_config_changed`, `virtio_reset_device`, `virtio_device_freeze/restore`, `virtio_device_reset_prepare/done`, `virtio_bus`, sysfs attributes `device/vendor/status/modalias/features`.
- Dependencies: virtio config ops supplied by transports, debug helpers from `virtio_debug.c`, memory-access policy hook from `virtio_anchor.c`, OF helpers, and IDA for unique naming.
- Integration role: central bus glue between transports and device drivers; all virtio drivers in this subset depend on the probe/remove/feature negotiation implemented here.
- Risks: `virtio_check_driver_offered_feature()` hard-`BUG()`s if a driver checks an undeclared feature; feature validation order is strict and failures set `FAILED` status; config-change delivery is deferred/latched under `config_lock`, so driver misuse of disable/enable APIs can lose assumptions about immediate callbacks.
- Study notes: probe flow is: set DRIVER status, read device features, intersect with driver features, preserve transport bits, finalize features, optional driver `validate`, set `FEATURES_OK`, call driver `probe`, then mark `DRIVER_OK` if needed; restore paths largely replay this sequence.

## `sources/bpf-next/drivers/virtio/virtio_anchor.c`
- Purpose: small policy/indirection unit for restricted-memory-access handling in virtio.
- Important symbols: `virtio_require_restricted_mem_acc`, `virtio_check_mem_acc_cb`.
- Dependencies: consumed by `virtio.c` during `virtio_features_ok()`.
- Integration role: exports a default callback pointer that other code can override, allowing platform-wide policy on whether `VIRTIO_F_VERSION_1` and `VIRTIO_F_ACCESS_PLATFORM` are mandatory.
- Risks: global function pointer policy is simple but process-wide; incorrect override affects all virtio devices.
- Study notes: default behavior is permissive (`virtio_no_restricted_mem_acc` returns false); `virtio_require_restricted_mem_acc()` is a helper that always returns true for use as a replacement callback.

## `sources/bpf-next/drivers/virtio/virtio_balloon.c`
- Purpose: virtio balloon driver implementing inflate/deflate, stats reporting, free-page hinting, page reporting, OOM deflation, migration support, and PM integration.
- Important symbols: `struct virtio_balloon`, work items `update_balloon_stats_work`, `update_balloon_size_work`, `report_free_page_work`; queue helpers `tell_host`, `fill_balloon`, `leak_balloon`; feature-dependent paths around `VIRTIO_BALLOON_F_STATS_VQ`, `FREE_PAGE_HINT`, `REPORTING`, `DEFLATE_ON_OOM`, `PAGE_POISON`.
- Dependencies: virtio core/queues/config, generic balloon framework, shrinker API, page reporting, OOM notifier, PM wakeup APIs, and optional migration support.
- Integration role: turns hypervisor balloon targets and ancillary virtio-balloon features into Linux MM interactions; config-changed callbacks schedule freezable work rather than doing balloon changes inline.
- Risks: many behaviors are feature-conditional and stateful, so teardown ordering matters; `tell_host()` waits synchronously for host ack, which can stall work paths; free-page hinting/reporting has several queue-size and config-id assumptions; memory accounting is in balloon-page units, not native pages.
- Study notes: legacy balloon config is explicitly little-endian; balloon size adjustments are incremental and requeue until target is reached; wakeup-source handling is manual because transport and driver wakeup sources cannot be nested directly.

## `sources/bpf-next/drivers/virtio/virtio_debug.c`
- Purpose: debugfs support for inspecting device-advertised virtio features and runtime filtering of negotiated features.
- Important symbols: `virtio_debug_device_init`, `virtio_debug_device_filter_features`, `virtio_debug_device_exit`, plus per-file debugfs handlers for `device_features`, `filter_features`, and add/del/clear controls.
- Dependencies: debugfs, seq_file helpers, and the feature-bitset helpers from virtio core headers.
- Integration role: optional instrumentation layer invoked from `virtio.c`; filtering happens before feature finalization so it can emulate missing host features for testing.
- Risks: debugfs writes can intentionally perturb negotiation and driver behavior; no locking is visible around `debugfs_filter_features`, so it assumes use during setup/testing rather than concurrent renegotiation.
- Study notes: `filter_features` is subtractive via `andnot`; the interface is bit-number oriented rather than symbolic.

## `sources/bpf-next/drivers/virtio/virtio_dma_buf.c`
- Purpose: helper layer for dma-bufs exported by virtio drivers, with UUID-aware validation/access.
- Important symbols: `virtio_dma_buf_export`, `virtio_dma_buf_attach`, `is_virtio_dma_buf`, `virtio_dma_buf_get_uuid`.
- Dependencies: generic dma-buf API and `struct virtio_dma_buf_ops` contract from `linux/virtio_dma_buf.h`.
- Integration role: standardizes how virtio exporters expose dma-bufs so other virtio consumers can detect them and query a stable UUID.
- Risks: validation is signature-based (`attach == virtio_dma_buf_attach`), so misuse of ops wiring will make an exporter invisible or invalid; wrapper only checks minimal invariants.
- Study notes: `virtio_dma_buf_export()` requires `exp_info->ops` to be the embedded `ops` inside a `virtio_dma_buf_ops`, and requires a `get_uuid` implementation.

## `sources/bpf-next/drivers/virtio/virtio_input.c`
- Purpose: virtio input frontend mapping virtio input config/virtqueues to the Linux input subsystem.
- Important symbols: `struct virtio_input`, event/status queue handlers `virtinput_recv_events` / `virtinput_recv_status`, config readers `virtinput_cfg_select/bits/abs`, lifecycle functions `virtinput_probe/remove/freeze/restore`.
- Dependencies: virtio core, input core/MT support, virtio input UAPI structs, DMA-aware queue helper `virtqueue_add_inbuf_cache_clean`.
- Integration role: discovers device capabilities from virtio config space, configures an `input_dev`, feeds guest input events from the event virtqueue, and sends status/LED feedback back through the status virtqueue.
- Risks: status updates are best-effort and silently dropped on allocation/queueing failures; driver requires `VIRTIO_F_VERSION_1`; the EV_MSC timestamp suppression for multitouch is a targeted workaround for feedback amplification and is easy to miss when debugging timestamp behavior.
- Study notes: config-space bitmaps are byte streams, not native bitmaps; the driver only allocates as many preposted event buffers as fit in both vring and local `evts[64]`; `ready` is protected by a spinlock to gate queue callbacks during teardown and PM transitions.
