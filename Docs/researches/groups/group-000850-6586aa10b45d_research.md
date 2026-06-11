## `sources/bpf-next/arch/powerpc/platforms/pseries/iommu.c`
- Purpose: pSeries PCI DMA/IOMMU implementation for bare-metal and LPAR, including TCE table management, dynamic DMA windows (DDW), and optional IOMMU API/VFIO table-group support.
- Important symbols/config: `iommu_pseries_alloc_table/group()`, `iommu_table_pseries_ops`, `iommu_table_lpar_multi_ops`, `enable_ddw()`, `spapr_tce_table_group_ops`, `iommu_init_early_pSeries()`. Behavior is heavily gated by `CONFIG_IOMMU_API`, `CONFIG_SPAPR_TCE_IOMMU`, firmware feature bits (`FW_FEATURE_LPAR`, `PUT_TCE_IND`, `STUFF_TCE`), and boot params `disable_ddw` / `multitce=off`.
- Dependencies: RTAS (`ibm,query/create/remove/reset-pe-dma-window`), paravirt hcalls (`plpar_tce_*`), OF properties (`ibm,dma-window`, `ibm,ddw-applicable`, `ibm,ddw-extensions`, `DIRECT64_PROPNAME`, `DMA64_PROPNAME`), PCI `pci_dn`/PHB state, Linux IOMMU core, memory/OF notifier chains.
- Integration role: installs `pseries_pci_controller_ops.{dma_bus_setup,dma_dev_setup,iommu_bypass_supported}`, sets `dma_iommu_ops`, creates per-device/per-bus table groups, optionally enables DDW direct mapping and dynamic windows, and updates mappings on memory hotplug / OF detach.
- Risks: large state machine around default-window removal vs DDW creation, multiple shared lists (`dma_win_list`, `failed_ddw_pdn_list`) with mixed lock types, fallback/error paths that must keep OF properties and table slots (`tables[0]`/`tables[1]`) consistent, and direct-map assumptions bounded by `ddw_memory_hotplug_max()` / vPMEM handling.
- Study notes: table index `0` is the default window, index `1` is an extra DDW unless the default is removed; direct DDW pre-populates TCEs for RAM via `walk_system_ram_range()`, while dynamic DDW builds a new `iommu_table`; notifier cleanup mirrors the OF/runtime DDW bookkeeping.

## `sources/bpf-next/arch/powerpc/platforms/pseries/kexec.c`
- Purpose: tears down per-CPU pSeries/SPAPR state during kexec or crash shutdown.
- Important symbols/config: `pseries_kexec_cpu_down(int crash_shutdown, int secondary)`, with SPLPAR deregistration guarded by `FW_FEATURE_SPLPAR`; interrupt teardown chooses XIVE (`xive_teardown_cpu()`, `xive_shutdown()`) or XICS (`xics_kexec_teardown_cpu()`).
- Dependencies: VPA/DTL/SLB-shadow hypervisor unregister helpers, CPU ID helpers, interrupt-controller backends.
- Integration role: called from the platform kexec path to stop hypervisor-managed CPU metadata before handing off to the next kernel.
- Risks: crash path intentionally skips hypervisor unregister calls, so stale hypervisor-side registrations may persist; teardown ordering differs for boot CPU vs secondary CPUs.
- Study notes: the function is deliberately narrow: deregister SPLPAR bookkeeping first, then shut down the active interrupt virtualization backend.

## `sources/bpf-next/arch/powerpc/platforms/pseries/lpar.c`
- Purpose: core pSeries LPAR support: VPA/DTL registration, dispatch-statistics plumbing, HPT/radix process-table registration, hash MMU hypervisor operations, HPT resize, CMO page hinting, and hcall tracing helpers.
- Important symbols/config: `alloc_dtl_buffers()`, `register_dtl_buffer()`, `vpa_init()`, `hpte_init_pseries()`, `radix_init_pseries()`, `pseries_lpar_register_process_table()`, `pseries_lpar_resize_hpt()`, `pseries_lpar_read_hblkrm_characteristics()`, `h_get_mpp()`, `h_get_mpp_x()`. Major feature fences: `CONFIG_PPC_SPLPAR`, `CONFIG_PPC_64S_HASH_MMU`, `CONFIG_PPC_RADIX_MMU`, `CONFIG_PPC_SMLPAR`, `CONFIG_TRACEPOINTS`.
- Dependencies: hypervisor calls (`plpar_*`, `H_*` opcodes), lppaca/paca per-CPU structures, procfs/debugfs, CPU hotplug, stop_machine, PAPR sysparm, VPHN associativity, MMU hash/radix infrastructure.
- Integration role: wires platform MMU ops for hashed LPAR, exposes VPA/dispatch telemetry, provides resize/flush/invalidate implementations, and exports memory entitlement hcalls used elsewhere.
- Risks: many concurrency-sensitive paths rely on per-CPU buffers, `dtl_access_lock`, hotplug state, and hypervisor return-code conventions; HPT invalidation and resize code is correctness-critical and architecture-specific; `BUG_ON()` is used in several low-level MMU paths.
- Study notes: `H_BLOCK_REMOVE` support is discovered dynamically into `hblkrm_size[][]`; dispatch stats are opt-in via procfs and create delayed workers per CPU; `arch_free_page()` only hints unused pages when hash MMU + CMO support are active.

## `sources/bpf-next/arch/powerpc/platforms/pseries/lparcfg.c`
- Purpose: implements `/proc/powerpc/lparcfg`, exposing partition configuration and allowing selected entitlement updates on SPLPAR systems.
- Important symbols/config: `h_get_ppp()`, `parse_ppp_data()`, `parse_mpp_data()`, `parse_mpp_x_data()`, `read_lpar_name()`, `lparcfg_write()`, `lparcfg_init()`. Writable parameters are `partition_entitled_capacity`, `capacity_weight`, `entitled_memory`, `entitled_memory_weight`.
- Dependencies: hypervisor calls `H_GET_PPP/H_SET_PPP/H_PIC/H_GET_EM_PARMS`, exported `h_get_mpp()/h_get_mpp_x()`, RTAS/PAPR sysparm for partition name and shared-proc attrs, `lppaca`, `vio_cmo_entitlement_update()`, `pseries_vas_dlpar_cpu()`, DRMEM info.
- Integration role: user-facing reporting/control surface for LPAR CPU/memory entitlements and partition statistics; initialized with `machine_device_initcall`.
- Risks: proc write path accepts ad-hoc `key=value` text, uses legacy `simple_strtoul()`, and maps hypervisor status codes manually; values shown depend on firmware feature presence and DT properties, so output is platform-variable.
- Study notes: SPLPAR path is much richer than non-SPLPAR; `boot_pool_idle_time` is captured at init for later delta-based tools; `show_gpci_data()` opportunistically exposes an affinity score from `H_GET_PERF_COUNTER_INFO`.

## `sources/bpf-next/arch/powerpc/platforms/pseries/mobility.c`
- Purpose: handles partition migration/mobility, including suspend/join orchestration, post-migration device-tree refresh, and sysfs control.
- Important symbols/config: `post_mobility_fixup()`, `pseries_migrate_partition()`, `pseries_suspend()`, `do_join()`, `do_suspend()`, `pseries_devicetree_update()`, `update_dt_node()`, `delete_dt_node()`, `mobility_sysfs_init()`. `CONFIG_PPC_WATCHDOG` adds watchdog timeout scaling.
- Dependencies: RTAS update-nodes/update-properties and `ibm,suspend-me`, H_JOIN/H_VASI_* hcalls, stop_machine, OF/DLPAR helpers, cacheinfo rebuild, VAS/HVPIPE migration hooks, security mitigation re-init.
- Integration role: migration entrypoint for the RTAS syscall path and `/sys/kernel/mobility/migration`; refreshes platform state after resume on the target host.
- Risks: suspend path coordinates all CPUs with `stop_machine()` and H_JOIN retries; DT update code mutates live OF nodes/properties and deliberately ignores `ibm,platform-facilities` removal/add semantics; migration error handling depends on VASI state-machine behavior.
- Study notes: `pseries_suspend_info` uses a shared atomic counter plus `done` flag to ensure only one CPU wakes the rest; after migration, firmware is reactivated before rebuilding the device tree and cache hierarchy view.

## `sources/bpf-next/arch/powerpc/platforms/pseries/msi.c`
- Purpose: pSeries MSI/MSI-X allocation layer using RTAS to allocate interrupt sources and Linux MSI parent domains to expose them.
- Important symbols/config: `rtas_change_msi()`, `rtas_prepare_msi_irqs()`, `msi_quota_for_device()`, `pseries_msi_ops_prepare/teardown()`, `pseries_irq_domain_alloc/free()`, `pseries_msi_allocate_domains()`, `rtas_msi_init()`.
- Dependencies: RTAS functions `ibm,query-interrupt-source-number` and `ibm,change-msi`, OF properties `ibm,req#msi`, `ibm,req#msi-x`, `ibm,pe-total-#msi`, PCI EEH topology, generic MSI-lib/irqdomain infrastructure.
- Integration role: computes per-PE quotas, asks firmware for MSI/MSI-X vectors, maps resulting HW IRQs into Linux domains, and disables stale firmware-assigned MSI during PCI fixup.
- Risks: RTAS allocation is all-or-nothing per device, quota math depends on OF topology and device requests, and there is a Gen2-specific 32-bit MSI address hack for older firmware behavior.
- Study notes: MSI-X requests may be rounded up to a power of two if quota permits; teardown disables all MSI on the device rather than individual vectors because firmware lacks per-vector disable.

## `sources/bpf-next/arch/powerpc/platforms/pseries/nvram.c`
- Purpose: RTAS-backed NVRAM access and error-log partition management for pSeries.
- Important symbols/config: `pSeries_nvram_read()`, `pSeries_nvram_write()`, `pSeries_nvram_get_size()`, `nvram_write_error_log()`, `nvram_read_error_log()`, `nvram_clear_error_log()`, `clobbering_unread_rtas_event()`, `pSeries_nvram_init()`.
- Dependencies: OF `nvram` node and `#bytes`, RTAS `NVRAM_FETCH`/`NVRAM_STORE`, generic nvram partition helpers (`nvram_scan_partitions()`, `nvram_*_partition()`), `ppc_md` hooks.
- Integration role: installs platform NVRAM read/write callbacks and manages OS/RTAS/oops log partitions during boot.
- Risks: I/O is chunked through a shared 32-byte static buffer under a spinlock; error-log overwrite avoidance relies on wall-clock timing (`last_unread_rtas_event`) rather than explicit consumer acknowledgement.
- Study notes: `nvram_clear_error_log()` only flips the “already logged” flag in NVRAM; init splits into partition scan (`machine_arch_initcall`) and low-level RTAS hookup (`pSeries_nvram_init()`).

## `sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.c`
- Purpose: small OF utility helpers for pSeries path parsing and DRC-info cell decoding.
- Important symbols/config: `pseries_of_derive_parent()`, `of_read_drc_info_cell()`.
- Dependencies: OF core string/u32 iteration helpers, `struct of_drc_info`.
- Integration role: supports DLPAR/device-tree update code elsewhere by deriving parent nodes from full paths and parsing encoded DRC descriptor arrays.
- Risks: `pseries_of_derive_parent()` returns `ERR_PTR()` on invalid root/path cases and allocates a temporary substring for non-root parents; callers must handle error pointers and reference counts correctly.
- Study notes: `of_read_drc_info_cell()` walks a mixed string/u32 encoded property format and advances `*curval` in place, so callers can iterate entries sequentially.

## `sources/bpf-next/arch/powerpc/platforms/pseries/of_helpers.h`
- Purpose: header declaration for pSeries OF helper APIs.
- Important symbols/config: declares `pseries_of_derive_parent(const char *path)`.
- Dependencies: `linux/of.h`.
- Integration role: exposes the helper to other pSeries platform code.
- Risks: minimal; consumers still need to know that the implementation returns `ERR_PTR()` rather than `NULL` on failure.
- Study notes: this header does not declare `of_read_drc_info_cell()`, which is exported separately via the wider OF/PowerPC headers.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.c`
- Purpose: userspace-facing HVPIPE transport for exchanging messages with hypervisor-managed sources such as HMCs.
- Important symbols/config: `rtas_ibm_receive_hvpipe_msg()`, `rtas_ibm_send_hvpipe_msg()`, `papr_hvpipe_dev_create_handle()`, per-handle read/write/poll/release ops, `hvpipe_event_interrupt()`, `hvpipe_migration_handler()`, `papr_hvpipe_init()`.
- Dependencies: RTAS send/receive-hvpipe functions, RTAS work-area API, event-source IRQs, miscdevice/anon-inode FDs, PAPR sysparm `HVPIPE_ENABLE`, migration hooks from `mobility.c`.
- Integration role: exposes `/dev/papr-hvpipe` plus per-source anonymous FDs; IRQ handler wakes waiting readers or drains unclaimed messages so the single hypervisor pipe does not remain blocked.
- Risks: only one open handle per source ID, global `hvpipe_feature` is used to hard-disable access during migration, and message draining on release/unclaimed events is essential because hypervisor only sends a new event after the old payload is read.
- Study notes: user-visible framing adds `struct papr_hvpipe_hdr` before payload; current implementation only supports HMC sources and effectively only one 4K buffer-list entry per send.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-hvpipe.h`
- Purpose: local constants/types shared by the HVPIPE implementation.
- Important symbols/config: `HVPIPE_HMC_ID_MASK`, `HVPIPE_MAX_WRITE_BUFFER_SIZE`, `RTAS_HVPIPE_CLOSED`, `enum hvpipe_migrate_action`, `struct hvpipe_source_info`, `struct hvpipe_event_buf`.
- Dependencies: wait queues, list heads, UAPI header’s protocol header/flags.
- Integration role: defines per-source bookkeeping and event payload interpretation used by `papr-hvpipe.c` and migration integration.
- Risks: protocol/event semantics are encoded as simple flags and IDs, so producer/consumer must stay aligned with firmware/UAPI expectations.
- Study notes: source IDs are partitioned by high-byte type (`0x02` for HMC); event buffer only carries a source ID and one-byte event type.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-indices.c`
- Purpose: userspace interface for RTAS `ibm,get-indices`, `ibm,set-dynamic-indicator`, and `ibm,get-dynamic-sensor-state`.
- Important symbols/config: `rtas_ibm_get_indices()`, sequence helpers `indices_sequence_begin/end`, `papr_indices_create_handle()`, `papr_dynamic_indicator_ioc_set()`, `papr_dynamic_sensor_ioc_get()`, miscdevice `/dev/papr-indices`.
- Dependencies: RTAS work-area API, shared sequence/blob helpers in `papr-rtas-common.*`, UAPI `papr-indices.h`, global RTAS function locks (`rtas_ibm_get_indices_lock`, etc.).
- Integration role: snapshots sequence-based RTAS output into immutable blobs exposed through anonymous FDs, while also providing immediate ioctl-style dynamic sensor/indicator operations.
- Risks: `ibm,get-indices` sequences must not interleave, so correctness relies on the shared mutex and eager prefetch into a blob; dynamic indicator/sensor requests depend on location-code strings being NUL-terminated and within `LOC_CODE_SIZE`.
- Study notes: the read side returns fixed `RTAS_GET_INDICES_BUF_SIZE` chunks because the RTAS call does not report exact bytes written; `RTAS_SEQ_START_OVER` is translated to `-EAGAIN` so the common layer retries the whole sequence.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-phy-attest.c`
- Purpose: userspace interface for the sequence-based RTAS `ibm,physical-attestation` call.
- Important symbols/config: `struct rtas_phy_attest_params`, `rtas_physical_attestation()`, sequence helpers `phy_attest_sequence_begin/end`, `papr_phy_attest_create_handle()`, miscdevice `/dev/papr-physical-attestation`.
- Dependencies: RTAS work-area API, UAPI `papr-physical-attestation.h`, shared blob/sequence helpers in `papr-rtas-common.*`, `rtas_ibm_physical_attestation_lock`.
- Integration role: copies the user-provided attestation command into a RTAS-addressable work area, runs the complete response sequence in-kernel, and returns an FD for reading the accumulated response.
- Risks: command length comes from a big-endian field in the user-supplied command block and is trusted for the initial work-area copy; response handling relies on firmware honoring the work-area size and only warns on overflow.
- Study notes: unlike `papr-indices`, the per-request parameter object is dynamically allocated and freed in `phy_attest_sequence_end()` after blob generation completes.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-platform-dump.c`
- Purpose: userspace interface for sequence-based RTAS `ibm,platform-dump`.
- Important symbols/config: `struct ibm_platform_dump_params`, `rtas_ibm_platform_dump()`, `papr_platform_dump_create_handle()`, per-handle `read` and invalidate-ioctl handlers, miscdevice `/dev/papr-platform-dump`.
- Dependencies: RTAS work-area API, UAPI `papr-platform-dump.h`, anon-inode FDs, global `platform_dump_list` mutex/list to prevent duplicate retrieval of the same dump tag.
- Integration role: allows concurrent dump retrieval for different dump IDs, but serializes same-ID access; invalidation is a separate ioctl that issues the final NULL-buffer RTAS call after dump completion.
- Risks: handle state machine is strict: reads continue until RTAS returns complete, then userspace must explicitly invalidate; duplicate-ID prevention is process-global and tied to open handles; partial/oversized copy behavior depends on the 4K work-area limit.
- Study notes: `status` starts at an internal sentinel `RTAS_IBM_PLATFORM_DUMP_START`; completed dumps return `0` from read before userspace invalidates them.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.c`
- Purpose: common infrastructure for sequence-based RTAS miscdevice interfaces that prefetch data into immutable blobs.
- Important symbols/config: `struct papr_rtas_blob` helpers, `papr_rtas_blob_generate()`, `papr_rtas_run_sequence()`, `papr_rtas_retrieve()`, `papr_rtas_setup_file_interface()`, `papr_rtas_sequence_should_stop()`, common read/release/seek handlers.
- Dependencies: anon-inode file creation, `kvrealloc`/`kvfree`, current task signal state, sequence callbacks supplied by feature-specific drivers.
- Integration role: used by `papr-indices.c`, `papr-phy-attest.c`, and similar code to hide retry/restart logic and expose RTAS results as read-only file descriptors.
- Risks: blob generation accumulates all sequence data in memory before returning an FD, so large outputs scale with total payload size; `-EAGAIN` retry semantics assume sequence restart is transient.
- Study notes: stopping logic distinguishes initial state from a true `RTAS_SEQ_COMPLETE`; `papr_rtas_setup_file_interface()` frees the blob only if anon-inode creation fails.

## `sources/bpf-next/arch/powerpc/platforms/pseries/papr-rtas-common.h`
- Purpose: shared declarations and sequence-status constants for the common RTAS blob framework.
- Important symbols/config: `RTAS_SEQ_COMPLETE`, `RTAS_SEQ_MORE_DATA`, `RTAS_SEQ_START_OVER`, `struct papr_rtas_blob`, `struct papr_rtas_sequence`, and exported helper prototypes.
- Dependencies: basic Linux types plus `struct file_operations`/`struct file` users in includers.
- Integration role: contract layer between feature-specific PAPR RTAS drivers and `papr-rtas-common.c`.
- Risks: callers must obey the callback contract precisely, especially around `seq->error`, `begin/end` lifetime rules, and `work()` returning `NULL` only when done or failed.
- Study notes: comments document the intended retry/error semantics clearly; the abstraction is sequence-oriented rather than RTAS-call-specific.
