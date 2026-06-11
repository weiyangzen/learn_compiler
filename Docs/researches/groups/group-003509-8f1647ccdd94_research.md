## `sources/bpf-next/drivers/virtio/virtio_mem.c`
- Purpose: full `virtio-mem` guest driver for dynamic memory hotplug/unplug. It manages device-backed RAM as either Sub Block Mode (SBM) or Big Block Mode (BBM), translates device size requests into Linux memory add/remove/offline operations, and exposes a `virtio_driver`.
- Important symbols/config:
  - Module params: `unplug_online`, `force_bbm`, `bbm_block_size`.
  - Core state: `struct virtio_mem` with virtqueue request/response buffers, hotplug state, retry timer, notifier blocks, resource/memory-group metadata, and separate SBM/BBM tracking arrays.
  - State machines: `enum virtio_mem_sbm_mb_state` and `enum virtio_mem_bbm_bb_state`.
  - Retry/backpressure: `offline_threshold`, `offline_size`, `config_changed`, `wq_active`, `retry_timer_ms`.
- Dependencies: Linux memory hotplug APIs (`add_memory_driver_managed`, `remove_memory`, `offline_and_remove_memory`), page allocator/contig alloc, memory/PM notifier chains, `online_page` callback infrastructure, NUMA helpers, virtio request/response ABI from `linux/virtio_mem.h`.
- Integration role:
  - `virtio_mem_probe()` allocates driver state, initializes virtqueue/config, selects kdump vs hotplug mode, and queues initial work.
  - `virtio_mem_run_wq()` is the control loop: refresh config, clean leftovers, then plug or unplug toward `requested_size`.
  - SBM tracks per-memory-block plus per-subblock bitmaps; BBM tracks coarser per-big-block states.
  - Online/offline notifier callbacks keep internal state aligned with Linux MM and gate invalid onlining.
  - Fake-offline helpers let the driver reclaim online pages before unplugging while preserving MM invariants.
- Risks:
  - Locking is subtle: `hotplug_mutex`, notifier reentrancy, RCU device list, and temporary unlocks around MM calls. Many paths rely on exact ordering.
  - State counters are enforced with `BUG_ON`; any accounting bug is fatal.
  - Some failures are only partially recoverable (`add_memory()` cleanup note, unplug after partial progress, fake-offline rollback).
  - BBM/SBM mode choice and alignment can make parts of the device unusable.
- Study notes: read in this order: mode selection in `virtio_mem_init_hotplug()`, request transport (`virtio_mem_send_*`), SBM plug/unplug flow, BBM unplug flow, notifier callbacks, then kdump `/proc/vmcore` support.

## `sources/bpf-next/drivers/virtio/virtio_mmio.c`
- Purpose: transport driver for virtio devices exposed as MMIO platform devices, supporting static platform entries, DT/ACPI discovery, and optional command-line instantiation.
- Important symbols/config:
  - `struct virtio_mmio_device` stores embedded `virtio_device`, `platform_device`, MMIO base, and transport version.
  - `virtio_mmio_config_ops` provides config/queue/status/shm callbacks.
  - `VIRTIO_MMIO_VRING_ALIGN` is fixed to `PAGE_SIZE`.
  - Optional `CONFIG_VIRTIO_MMIO_CMDLINE_DEVICES` adds `device=` parameter parsing and dynamic `platform_device` registration.
- Dependencies: platform bus, DT/ACPI matching, MMIO register ABI from `uapi/linux/virtio_mmio.h`, `virtio_ring`, DMA API, IRQ core.
- Integration role:
  - `virtio_mmio_probe()` validates magic/version/device-id, sets DMA masks, wires config ops, then registers the embedded virtio device.
  - `vm_find_vqs()` requests the shared IRQ and allocates queues via `vm_setup_vq()`.
  - Version 1 uses legacy PFN-style queue setup; version 2 uses split 64-bit descriptor/avail/used addresses and `QUEUE_READY`.
  - Interrupts multiplex config change and vring notifications.
- Risks:
  - `vm_get()`/`vm_set()` only support lengths 1/2/4/8 and `BUG()` otherwise.
  - Version 1 queue PFNs must fit in 32 bits; high-memory guests can fail queue setup.
  - Shared IRQ plus per-device queue walk can be noisy under interrupt storms.
  - Command-line parser accepts raw physical/IRQ inputs; malformed or overlapping entries are user risk.
- Study notes: compare version-1 vs version-2 queue activation paths, then inspect `vm_interrupt()` and the `find_vqs`/`del_vqs` lifecycle.

## `sources/bpf-next/drivers/virtio/virtio_pci_admin_legacy_io.c`
- Purpose: SR-IOV admin-queue helpers that let a PF proxy legacy configuration-space style operations for a VF/member device.
- Important symbols/config:
  - `virtio_pci_admin_has_legacy_io()` checks PF availability, `VIRTIO_F_ADMIN_VQ`, and that `supported_cmds` contains `VIRTIO_LEGACY_ADMIN_CMD_BITMAP`.
  - Internal helpers: `virtio_pci_admin_legacy_io_write()` and `_read()` build `virtio_admin_cmd` requests with SR-IOV `group_type` and `group_member_id = vf_id + 1`.
  - Exported APIs cover common cfg read/write, device cfg read/write, and notify BAR/offset lookup.
- Dependencies: PF lookup via `virtio_pci_vf_get_pf_dev()`, modern admin queue execution via `vp_modern_admin_cmd_exec()`, virtio admin command structs from `linux/virtio_pci_admin.h`, PCI SR-IOV VF numbering.
- Integration role: this file is a thin RPC layer for VF-facing consumers that need legacy IO semantics without direct legacy BAR access.
- Risks:
  - Callers must serialize access per VF/device; file does not enforce ordering.
  - Offsets/sizes are `u8`, so request format is intentionally narrow.
  - Support is all-or-nothing for the legacy command bitmap.
  - `notify_info` scans returned entries linearly and fails with `-ENOENT` if flags do not match exactly.
- Study notes: pair this with `virtio_pci_modern.c` admin-queue execution and `virtio_pci_common.h` bitmaps to understand how PF capabilities gate VF helpers.

## `sources/bpf-next/drivers/virtio/virtio_pci_common.c`
- Purpose: shared virtio-pci transport layer used by both legacy and modern PCI implementations: probing, interrupt strategy, virtqueue discovery, PM hooks, SR-IOV control, and reset/error handling.
- Important symbols/config:
  - Module param `force_legacy` optionally biases transitional devices to legacy mode.
  - Core helpers: `vp_find_vqs()`, `vp_del_vqs()`, `vp_notify()`, `vp_synchronize_vectors()`, `vp_set_vq_affinity()`.
  - IRQ/vector policy enum `vp_vq_vector_policy` drives fallback from per-VQ MSI-X to shared MSI-X to INTx.
  - PCI driver hooks: `virtio_pci_probe/remove`, `sriov_configure`, reset prepare/done.
- Dependencies: `virtio_pci_common.h` structs/callbacks, `virtio_pci_legacy_*`, `virtio_pci_modern_*`, PCI/MSI-X APIs, virtio core registration, SR-IOV APIs.
- Integration role:
  - `virtio_pci_probe()` allocates `virtio_pci_device`, enables PCI, chooses modern or legacy probe path, then registers the virtio device.
  - `vp_find_vqs_*()` allocates queue metadata, requests interrupts, and delegates queue-specific setup to the active backend.
  - Maintains two IRQ dispatch lists: normal `virtqueues` and `slow_virtqueues` sharing the config vector.
  - Exposes PF lookup for VF admin helpers through `virtio_pci_vf_get_pf_dev()`.
- Risks:
  - Cleanup paths are dense: per-VQ IRQs, shared IRQs, affinity masks, vectors, and queue metadata must stay consistent.
  - Queue index handling differs when an admin queue exists; backend `avq_index()` correctness matters.
  - Surprise removal relies on `virtio_break_device()` before teardown.
  - SR-IOV enablement is restricted to `DRIVER_OK` and unassigned VFs; misuse returns hard failures.
- Study notes: start with `virtio_pci_probe()`, then `vp_find_vqs()`, then compare how legacy/modern backends populate `setup_vq`, `del_vq`, and `config_vector`.

## `sources/bpf-next/drivers/virtio/virtio_pci_common.h`
- Purpose: shared declarations for virtio-pci transports, queue metadata, admin-queue state, exported helpers, and admin-command capability bitmaps.
- Important symbols/config:
  - `struct virtio_pci_vq_info`: wraps a `virtqueue`, list node, and MSI-X vector.
  - `struct virtio_pci_admin_vq`: admin virtqueue metadata, lock, supported command/cap bitmaps, object ID allocator, and queue name/index.
  - `struct virtio_pci_device`: master per-device object containing embedded `virtio_device`, legacy/modern unions, IRQ/list state, queue array, admin queue, and backend function pointers.
  - Bitmaps: `VIRTIO_LEGACY_ADMIN_CMD_BITMAP`, `VIRTIO_DEV_PARTS_ADMIN_CMD_BITMAP`, and config-gated `VIRTIO_ADMIN_CMD_BITMAP`.
- Dependencies: virtio core, PCI, virtio ring, modern/legacy headers, admin command definitions, `ida` indirectly via admin queue users.
- Integration role: this header is the contract between `virtio_pci_common.c`, legacy backend, modern backend, and admin helper modules.
- Risks:
  - Function pointer contract is central; probe must populate the right callbacks before generic paths run.
  - Admin command bitmap changes alter exported VF capabilities.
  - The comment explicitly warns legacy IO assumptions are architecture-sensitive; config gating matters.
- Study notes: understand `struct virtio_pci_device` first; most cross-file control flow hangs off its callback slots and queue/admin substructures.

## `sources/bpf-next/drivers/virtio/virtio_pci_legacy.c`
- Purpose: legacy virtio-pci transport backend implementing `virtio_config_ops` and queue lifecycle on top of low-level legacy register helpers.
- Important symbols/config:
  - Config ops: `vp_get_features`, `vp_finalize_features`, `vp_get/set`, `vp_get/set_status`, `vp_reset`.
  - Queue hooks: `setup_vq()`, `del_vq()`, `vp_config_vector()`.
  - `virtio_pci_legacy_probe()` fills backend callbacks into `struct virtio_pci_device` and marks `is_legacy = true`.
- Dependencies: low-level exported accessors from `virtio_pci_legacy_dev.c`, common queue/IRQ code in `virtio_pci_common.c`, legacy register layout macros from `linux/virtio_pci_legacy.h`.
- Integration role:
  - Converts generic virtio config access into bytewise IO port/MMIO accesses.
  - Restricts feature negotiation to 32 bits.
  - Creates vrings with `VIRTIO_PCI_VRING_ALIGN`, writes queue PFN, and optionally binds MSI-X vectors.
- Risks:
  - Legacy queue PFN is 32-bit; high-memory ring placement fails with `-E2BIG`.
  - `vp_finalize_features()` `BUG_ON`s if negotiated features exceed 32 bits.
  - Reset correctness depends on reading status/ISR to flush posted writes and pending interrupts.
- Study notes: read alongside `virtio_pci_legacy_dev.c`; this file is mostly policy/lifecycle while the companion file is pure register access.

## `sources/bpf-next/drivers/virtio/virtio_pci_legacy_dev.c`
- Purpose: low-level exported helper library for legacy virtio-pci register access and BAR0 mapping.
- Important symbols/config:
  - `vp_legacy_probe()` validates device range `0x1000..0x103f`, ABI revision, DMA mask, requests region 0, and maps BAR0.
  - Accessors: `vp_legacy_get/set_features`, `vp_legacy_get/set_status`, queue vector/config vector setters, queue PFN setter, queue enabled/size getters.
  - `vp_legacy_remove()` unmaps and releases BAR0.
- Dependencies: PCI core, DMA API, legacy virtio PCI register macros/types from `linux/virtio_pci_legacy.h`.
- Integration role: provides the stable primitive operations consumed by `virtio_pci_legacy.c` and any other legacy-aware code.
- Risks:
  - Hardwired to BAR0 resource ownership and legacy device ID/revision conventions.
  - DMA setup only warns on failure and may continue in degraded/unsafe environments.
  - Accessors assume caller selects appropriate queue/device lifecycle ordering.
- Study notes: this file is the cleanest place to learn the legacy register model: feature/status fields, queue selection, PFN-based queue activation, and MSI-X vector programming.

## `sources/bpf-next/drivers/virtio/virtio_pci_modern.c`
- Purpose: modern virtio-pci transport backend, including extended feature negotiation, queue reset support, admin virtqueue bring-up, shared-memory region discovery, and VF admin command helpers.
- Important symbols/config:
  - Feature/config ops: `vp_get_features`, `vp_finalize_features`, `vp_get/set`, `vp_generation`, status/reset, VQ reset enable/disable hooks.
  - Admin queue path: `vp_modern_avq_done`, `vp_modern_admin_cmd_exec`, `virtio_pci_admin_cmd_list_init`, `virtio_pci_admin_cmd_cap_init`, dev-parts enablement.
  - Exported VF admin APIs: `virtio_pci_admin_has_dev_parts`, `virtio_pci_admin_mode_set`, object create/destroy, metadata get, dev-parts get/set.
- Dependencies: low-level modern helpers from `virtio_pci_modern_dev.c`, common PCI transport, virtio admin command ABI, IDA allocator, PCI shared-memory capabilities.
- Integration role:
  - `virtio_pci_modern_probe()` selects config ops with or without device-specific config space, installs backend callbacks, and initializes admin-VQ lock.
  - `vp_modern_find_vqs()` uses generic queue discovery then explicitly enables queues in common config.
  - On `DRIVER_OK`, admin queue activation queries supported commands/caps and programs optional driver capabilities.
- Risks:
  - Admin queue execution returns `-status` from device status codes; callers need to treat these as transport-specific negatives.
  - Queue reset flow manipulates IRQ lists and `vq->reset`; incorrect sequencing can drop callbacks.
  - Capability-size checks in `vp_check_common_size()` are critical for optional fields like `queue_reset` and admin queue fields.
  - Shared-memory capability parsing rejects overflow/out-of-range BAR windows but only for visible capability types.
- Study notes: split study into three layers: generic config/queue ops, admin-VQ execution path, then VF-facing exported admin helpers.

## `sources/bpf-next/drivers/virtio/virtio_pci_modern_dev.c`
- Purpose: low-level modern virtio-pci capability discovery, BAR mapping, and common-config register accessors.
- Important symbols/config:
  - `vp_modern_probe()` discovers vendor capabilities (`COMMON_CFG`, `ISR_CFG`, `NOTIFY_CFG`, optional `DEVICE_CFG`), sets DMA masks, requests BARs, and maps needed regions.
  - `vp_modern_map_capability()` and `virtio_pci_find_capability()` implement validated capability parsing/mapping.
  - Exported accessors cover extended feature arrays, generation/status, queue reset/vector/address/enable/size, notify mapping, and admin queue index/count.
  - `check_offsets()` is a compile-time ABI guard for virtio PCI structure layouts.
- Dependencies: PCI config space/vendor capability ABI from `linux/virtio_pci_modern.h`, low-level `vp_ioread*/vp_iowrite*` helpers, BAR mapping APIs.
- Integration role: this is the hardware-facing substrate used by `virtio_pci_modern.c`; it abstracts raw common-config and capability semantics into typed helpers.
- Risks:
  - Capability parsing is sensitive to alignment, overflow, BAR consistency, and capability length; failures return early and block probe.
  - Notification area mapping may be whole-capability or per-queue depending on size; callers must tolerate `pci_iomap_range()` per queue.
  - Several reset/enable helpers poll with `msleep(1)`, so device misbehavior can stall paths.
  - Device-ID mapping differs for transitional vs fully modern devices.
- Study notes: read `vp_modern_probe()` first, then the exported queue/config helpers. `check_offsets()` is useful for seeing which PCI layout fields this driver treats as ABI-critical.
