## `sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_drv.c`
- Purpose: top-level HabanaLabs kernel driver entrypoint. It binds PCI devices, registers the DRM accel device, exposes file operations/ioctls, and owns module init/exit plus suspend/resume/reset glue.
- Important symbols/config: module params `timeout_locked`, `reset_on_lockup`, `memory_scrub`, `boot_error_status_mask`; PCI ID table for Goya/Gaudi/Gaudi2 variants; `hl_driver`, `hl_fops`, `hl_pci_driver`; per-device setup via `set_driver_behavior_per_device`, `copy_kernel_module_params_to_device`, `fixup_device_params`.
- Dependencies: DRM accel/DRM core, PCI core, global minor allocator via `idr`, ASIC hooks through `hdev->asic_funcs`, and many lifecycle helpers declared elsewhere (`hl_device_init/fini`, `hl_ctx_create`, `hl_mmap`, reset/suspend/resume helpers).
- Integration role: `hl_pci_probe()` creates `hl_device`, identifies ASIC/revision, copies module policy into device state, allocates a device ID, then calls `hl_device_init()`. Open paths split between DRM compute (`hl_device_open`) and a separate control char-device path (`hl_device_open_ctrl`).
- Risks: `create_hdev()` ignores the return value of `fixup_device_params(hdev)` even though it can return `-EINVAL` for invalid firmware component combinations; open gating is heavily stateful (`is_in_dram_scrub`, `compute_ctx_in_release`, `is_compute_ctx_active`) so bugs here can manifest as spurious `-EAGAIN`/`-EBUSY`.
- Study notes: this file is the control-plane map for the whole driver. Follow from `hl_pci_probe` into `hl_device_init`, and from `hl_device_open` into context creation and ioctl handling.

## `sources/bpf-next/drivers/accel/habanalabs/common/habanalabs_ioctl.c`
- Purpose: implements INFO/DEBUG/control ioctl dispatch for compute and control devices, including user-copy marshalling and firmware-backed queries.
- Important symbols/config: large `HL_INFO_*` switch in `_hl_info_ioctl()`, `hl_debug_struct_size[]`, debug path `hl_debug_ioctl()`, control-device private ioctl table `hl_ioctls_control[]`, generic marshaller `_hl_ioctl()`.
- Dependencies: UAPI structs from `habanalabs_accel.h`, `copy_to_user`/`copy_from_user`, firmware helpers (`hl_fw_*`), ASIC callbacks (`get_events_stat`, `debug_coresight`, `is_device_idle`, `get_device_time`), eventfd, and captured error-info buffers on `hdev`.
- Integration role: INFO opcodes are split into those allowed even while the device is non-operational and those gated by `hl_device_operational()`. The control node reuses the same backend but blocks eventfd/event retrieval ops.
- Risks: many handlers trust user-provided output buffer size semantics and truncate silently; `send_fw_generic_request()` allows up to 1 MiB passthrough into firmware; `engine_status_info()` depends on ASIC code to fill `eng_data.actual_size` consistently. Error-event getters return success with zeroed output when no event is available, so callers must interpret “empty” carefully.
- Study notes: this file is mostly a catalog of externally visible telemetry. For ABI research, map each `HL_INFO_*` case to the returned structure and note which ones are available during reset/disable states.

## `sources/bpf-next/drivers/accel/habanalabs/common/hldio.c`
- Purpose: experimental NVMe direct-I/O path that tries to DMA storage data directly into device P2P memory regions.
- Important symbols/config: assumptions block at top is effectively part of the design contract; `struct hl_dio_fd`, `struct hl_direct_io`; `hl_dio_ssd2hl()` as synchronous read entrypoint; P2P region lifecycle in `hl_p2p_region_init()` / `hl_p2p_region_fini_all()`.
- Dependencies: `CONFIG_PCI_P2PDMA`, block layer `read_iter`, MMU translation via `hl_mmu_va_to_pa`, per-CPU inflight accounting, PCI P2P APIs (`pci_p2pdma_add_resource`, `pci_alloc_p2pmem`), and device capability `asic_prop.supports_nvme`.
- Integration role: validates the file descriptor (`O_DIRECT`, non-sparse, block-backed, P2P-capable), translates device VAs to P2P pages, builds a `bio_vec` iterator, and issues synchronous `read_iter` into device memory while the driver’s HLDIO path is enabled.
- Risks: `hl_direct_io()` increments inflight/context refs through `hl_dio_get_iopath()` before allocating `io->bv`; the immediate `-ENOMEM` return on `vzalloc` failure skips `hl_dio_put_iopath()`. Also `iov_iter_bvec(&io->iter, io->type, io->bv, 1, io->len_bytes)` passes `1` segment despite building `npages` vectors, which looks suspicious for multi-page I/O.
- Study notes: the code is self-described as constrained and future-facing. Treat it as opt-in plumbing around P2P memory registration plus a synchronous read prototype, not as a mature general storage subsystem.

## `sources/bpf-next/drivers/accel/habanalabs/common/hldio.h`
- Purpose: public header for the optional HLDIO feature, including compile-time gating, exposed structs, lifecycle/ioctl hooks, and fallback stubs.
- Important symbols/config: `CONFIG_HL_HLDIO` controls whether real APIs or `-EOPNOTSUPP`/`-ENOTTY` stubs are emitted; key structs are `hl_p2p_region`, `hl_dio_stats`, `hl_dio`; `hl_poll_timeout_condition` is a local polling macro specialized for this feature.
- Dependencies: kernel FS/types headers, per-CPU counters, ktime/delay helpers, and forward declarations for `hl_device`/`hl_ctx`/`file`.
- Integration role: lets the rest of the driver compile against one interface regardless of feature enablement; debugfs hooks are separately gated by `CONFIG_DEBUG_FS`.
- Risks: the header advertises additional APIs (`hl_hldio_init`, `hl_hldio_ioctl`, debugfs hooks) whose implementations are not in this prompt, so consumers must treat this as only part of the subsystem contract; the custom polling macro intentionally omits simulator support.
- Study notes: useful as the subsystem boundary document. It shows which pieces are core (`hl_dio_start/stop`, P2P region management) versus optional control/debug integration.

## `sources/bpf-next/drivers/accel/habanalabs/common/hw_queue.c`
- Purpose: owns hardware queue bookkeeping, queue memory setup/teardown, BD submission, CS/job scheduling, and sync-stream signal/wait initialization.
- Important symbols/config: pointer math helpers `hl_hw_queue_add_ptr`, `queue_free_slots`; submission primitive `hl_hw_queue_submit_bd`; per-queue sanity checks for `QUEUE_TYPE_EXT/INT/HW`; scheduling functions `ext_queue_schedule_job`, `int_queue_schedule_job`, `hw_queue_schedule_job`; queue lifecycle `hl_hw_queues_create/destroy/reset`.
- Dependencies: ASIC queue callbacks (`ring_doorbell`, `pqe_write`, `add_end_of_cb_packets`, `gen_signal_cb`, `gen_wait_cb`, queue locks), completion queues, CS/job objects, sync-stream SOB/monitor metadata, and staged-CS machinery.
- Integration role: this is the execution datapath between validated command submissions and hardware-visible queue entries. It also wires completion semantics by populating CQ state and shadow queues.
- Risks: CQ reservation unwind in `unroll_cq_resv` uses `completion_queue[i]` while reservation used `completion_queue[q->cq_id]`; if queue index and CQ index ever diverge, rollback can hit the wrong CQ counter. Signal/wait and staged-CS handling depend on tight lock/refcount ordering and are easy places for latent race bugs.
- Study notes: read this together with IRQ completion handling. The main flow is “sanity check and reserve” -> “special CS prep” -> “shadow bookkeeping” -> “write BD / ring doorbell”.

## `sources/bpf-next/drivers/accel/habanalabs/common/hwmon.c`
- Purpose: bridges device firmware sensor reporting into Linux hwmon, including legacy/new enum compatibility, channel-table construction, and runtime read/write callbacks.
- Important symbols/config: compatibility helpers `fixup_flags_legacy_fw`, `adjust_hwmon_flags`, `fixup_attr_legacy_fw`; builder `hl_build_hwmon_channel_info()`; hwmon ops `hl_read`, `hl_write`, `hl_is_visible`; per-sensor firmware message helpers like `hl_get_temperature`, `hl_set_power`.
- Dependencies: hwmon core, `hdev->asic_funcs->send_cpu_message`, firmware sensor arrays (`struct cpucp_sensor`), and `asic_prop.fw_app_cpu_boot_dev_sts0` feature bit `CPU_BOOT_DEV_STS0_MAP_HWMON_EN`.
- Integration role: at init, the driver converts firmware sensor descriptors into `hwmon_channel_info[]` and registers a hwmon device named from `cpucp_info.card_name`. Runtime sysfs operations translate hwmon enums back into CPUCP opcodes.
- Risks: compatibility logic is subtle because both firmware and kernel enum layouts changed over time; wrong flag/attr fixups would expose broken sysfs attributes. Read helpers zero out returned values on failure after logging, which can hide transient errors from naive userspace polling.
- Study notes: this file is mostly ABI translation. Research the firmware/kernel enum mapping first, then the registration path in `hl_hwmon_init()`.

## `sources/bpf-next/drivers/accel/habanalabs/common/irq.c`
- Purpose: completion queue, event queue, and user interrupt handling; also CQ/EQ allocation/reset helpers.
- Important symbols/config: pointer helpers `hl_cq_inc_ptr`, `hl_eq_inc_ptr`; CQ handler `hl_irq_handler_cq`; EQ handler `hl_irq_handler_eq`; user interrupt handlers and timestamp-wait processing; queue init/reset helpers `hl_cq_init/reset`, `hl_eq_init/reset`.
- Dependencies: workqueues (`cq_wq`, `cs_cmplt_wq`, `eq_wq`, `ts_free_obj_wq`), shadow CS/job arrays, user interrupt lists, ASIC callbacks (`handle_eqe`, `update_eq_ci`), and reset logic via `hl_device_cond_reset`.
- Integration role: CQ interrupts convert hardware completion entries into queued job/CS finish work and release CQ slots. EQ interrupts copy EQEs into work items for deferred ASIC-specific processing. User interrupts wake waiters or stamp timestamp buffers.
- Risks: `hl_irq_handler_eq()` drops back to clearing/advancing the EQ entry even if `kmalloc_obj(..., GFP_ATOMIC)` fails, so EQ events can be lost under memory pressure. Timestamp registration cleanup mixes fixed pools and dynamic fallback allocations in IRQ context, which is correct but complex.
- Study notes: pair this with `hw_queue.c`; the shadow queue/shadow CS indices written during submission are what IRQ-side code consumes to find software objects to complete.

## `sources/bpf-next/drivers/accel/habanalabs/common/memory.c`
- Purpose: the driver’s core memory subsystem: device DRAM allocation, host-userptr pin/map, VA range reservation, MMU map/unmap, dma-buf export, HW block mmap, timestamp-buffer allocation, and VM init/fini.
- Important symbols/config: DRAM pool via `gen_pool` and `phys_pg_pack_handles`; VA-range allocator around `hl_va_range` plus `get_va_block`/`add_va_block`; mapping paths `map_device_va()` / `unmap_device_va()`; userptr conversion `init_phys_pg_pack_from_userptr()`; dma-buf export path `export_dmabuf_from_addr()`; memory ioctl entry `hl_mem_ioctl()`.
- Dependencies: MMU helpers (`hl_mmu_*`), DMA-BUF core, SG tables, `pin_user_pages_fast`, PCI P2P DMA for exported DRAM, the per-file memory manager for timestamp buffers, and ASIC properties for page sizes/ranges/BAR layout.
- Integration role: this file is the memory ABI backend for `HL_MEM_OP_*`. It tracks DRAM allocations by handle, turns host or DRAM backing into physical page packs, reserves device VA space, programs the MMU, and records mappings in `ctx->mem_hash` for later unmap/export.
- Risks: memory accounting in non-VM DRAM mode explicitly trusts user input; hint-address handling is delicate because alignment, reserved hint ranges, and source-page offsets can force silent hint rejection unless `HL_MEM_FORCE_HINT` is set; dma-buf export only works when exported DRAM pages are reachable through the device BAR and the importer supports peer-to-peer DMA.
- Study notes: this is the best file for understanding the driver’s address model. Separate it mentally into four layers: physical DRAM pool, pinned host/userptr, virtual-range allocator, and MMU mapping/export plumbing.

## `sources/bpf-next/drivers/accel/habanalabs/common/memory_mgr.c`
- Purpose: small unified manager for driver-owned mmap-able buffers, using handle allocation plus refcounted lifetime management.
- Important symbols/config: `hl_mmap_mem_buf_get/put/put_handle`, allocator `hl_mmap_mem_buf_alloc`, mmap path `hl_mem_mgr_mmap`, teardown `hl_mem_mgr_fini`, handle encoding `(((u64)rc | mem_id) << PAGE_SHIFT)`.
- Dependencies: `idr`, `kref`, per-buffer polymorphic callbacks in `hl_mmap_mem_buf_behavior`, and VMA close handling through `hl_mmap_mem_buf_vm_close`.
- Integration role: used by higher-level features such as timestamp buffers and likely command buffers to expose kernel-managed objects to userspace through stable handles and one-shot mmap.
- Risks: teardown is best-effort if buffers are still referenced; `hl_mem_mgr_fini()` logs busy objects and leaves final destruction to later refcount drops. `hl_mem_mgr_mmap()` enforces single active mmap via `atomic_cmpxchg(&buf->mmap, 0, 1)`.
- Study notes: this is infrastructure, not policy. Research any concrete buffer type by finding its `hl_mmap_mem_buf_behavior` instance and then coming back here for common lifetime rules.

## `sources/bpf-next/drivers/accel/habanalabs/common/mmu/Makefile`
- Purpose: build fragment listing the common MMU implementation objects for the HabanaLabs driver.
- Important symbols/config: `HL_COMMON_MMU_FILES := common/mmu/mmu.o common/mmu/mmu_v1.o common/mmu/mmu_v2.o common/mmu/mmu_v2_hr.o`.
- Dependencies: kernel build system consumes this variable from a higher-level Makefile not shown here.
- Integration role: indicates the MMU subsystem is split into a shared core plus versioned backends, with a separate `mmu_v2_hr` variant.
- Risks: no conditional selection appears in this fragment, so feature gating must happen in a parent Makefile/Kconfig; object order suggests `mmu.o` provides shared entrypoints used by versioned files.
- Study notes: useful as a roadmap for further MMU reading; it tells you exactly which source files constitute the common MMU layer in this repository subset.
