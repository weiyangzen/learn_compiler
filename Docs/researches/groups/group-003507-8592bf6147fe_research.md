## `sources/bpf-next/drivers/virt/acrn/ioreq.c`
- Purpose: core ACRN I/O request pipeline. It pins the shared I/O request buffer, dispatches pending per-vCPU requests from hypervisor to matching clients, handles some PCI config PIO locally, and completes requests back to the hypervisor.
- Important symbols: `acrn_ioreq_client_create/destroy()`, `acrn_ioreq_dispatch()`, `ioreq_task()`, `acrn_ioreq_range_add/del()`, `handle_cf8cfc()`, `acrn_ioreq_init/deinit()`. Synchronization relies on `smp_store_release()/smp_load_acquire()`, client `ioreqs_map`, `ioreq_clients_lock`, per-client `range_lock`, waitqueues, and ordered workqueue `ioreq_wq`.
- Dependencies/integration: uses ACRN hypercalls `hcall_notify_req_finish()` and `hcall_set_ioreq_buffer()`, global `acrn_vm_list`, interrupt registration helpers, and per-VM client/default-client state from `acrn_drv.h`.
- Risks: `ioreq_dispatcher()` breaks on first `vm` with `!vm->ioreq_buf`, which assumes later list entries do not exist or are irrelevant; range matching is linear over clients and ranges; `acrn_in_range()` adds address+size-1 without obvious overflow guard; client teardown pauses global dispatch, so destruction is globally intrusive.
- Study notes: follow the state machine `PENDING -> PROCESSING -> COMPLETE`, the split between default userspace client vs kernel-thread clients, and the special reset path via `ACRN_VM_FLAG_CLEARING_IOREQ`.

## `sources/bpf-next/drivers/virt/acrn/irqfd.c`
- Purpose: maps an `eventfd` to ACRN MSI injection so userspace or kernel producers can trigger virtual interrupts into a VM.
- Important symbols: `struct hsm_irqfd`, `acrn_irqfd_assign/deassign/config()`, `hsm_irqfd_wakeup()`, `hsm_irqfd_shutdown()`, per-VM `irqfd_wq` and `irqfds` list.
- Dependencies/integration: depends on Linux `eventfd`, `poll`, workqueues, and `acrn_msi_inject()` from the VM code; duplicates are prevented by comparing `eventfd_ctx *`.
- Risks: wakeup callback can queue shutdown asynchronously on `POLLHUP`, so list membership is the lifetime guard; deassign returns success even if no matching irqfd was found; MSI parameters are trusted from `struct acrn_irqfd`.
- Study notes: the key pattern is custom poll waitqueue hookup so eventfd readiness directly drives interrupt injection.

## `sources/bpf-next/drivers/virt/acrn/mm.c`
- Purpose: manages guest memory mappings for ACRN VMs, including MMIO mappings and RAM mappings from userspace memory into guest physical space.
- Important symbols: `acrn_mm_region_add/del()`, `acrn_vm_memseg_map/unmap()`, `acrn_vm_ram_map()`, `acrn_vm_all_ram_unmap()`, helper `modify_region()`.
- Dependencies/integration: uses `hcall_set_memory_regions()`, pinned user pages, `vmap()`, `follow_pfnmap_*()` for PFNMAP VMAs, and per-VM `regions_mapping` bookkeeping for cleanup.
- Risks: RAM mapping path is complex and failure-sensitive; it mixes long-term pinning, compound-page handling, and a fixed `ACRN_MEM_MAPPING_MAX` slot table; `regions_mapping_count` is decremented on some failures but not compacted, so consumers must treat entries carefully; page pinning always requests `FOLL_WRITE`.
- Study notes: there are two distinct RAM cases: direct PFNMAP passthrough and pinned/vmapped anonymous/file-backed memory converted into batched hypervisor region ops.

## `sources/bpf-next/drivers/virt/acrn/vm.c`
- Purpose: VM lifecycle wrapper for ACRN create/destroy plus MSI injection helper.
- Important symbols: global `acrn_vm_list`, `acrn_vm_list_lock`, `acrn_vm_create()`, `acrn_vm_destroy()`, `acrn_msi_inject()`.
- Dependencies/integration: creation wires together I/O requests, ioeventfd, irqfd, and global VM registration; destruction unwinds those plus monitor page and RAM mappings.
- Risks: destroy order matters because global VM list is visible to I/O dispatch worker; if intermediate init succeeds and a later init fails, callers rely on this file’s unwind coverage; `acrn_msi_inject()` allocates in atomic context and can fail under pressure.
- Study notes: this file is the hub tying the ACRN submodules together.

## `sources/bpf-next/drivers/virt/coco/Kconfig`
- Purpose: top-level menu aggregation for confidential-computing guest drivers under `drivers/virt/coco`.
- Important configuration: gated by `if VIRT_DRIVERS`; sources sub-Kconfig files for EFI secrets, pKVM, SEV, TDX, Arm CCA, and generic guest collateral; defines bare `config TSM bool`.
- Dependencies/integration: `TSM` is a common umbrella symbol used by `tsm-core.o` in the Makefile.
- Risks/study notes: this file is policy-only; the main thing to track is which subdrivers select shared guest features like `TSM_REPORTS` and `TSM_MEASUREMENTS`.

## `sources/bpf-next/drivers/virt/coco/Makefile`
- Purpose: build wiring for confidential-computing drivers.
- Important configuration: subdirectories are keyed off `CONFIG_EFI_SECRET`, `CONFIG_ARM_PKVM_GUEST`, `CONFIG_SEV_GUEST`, `CONFIG_INTEL_TDX_GUEST`, `CONFIG_ARM_CCA_GUEST`; `tsm-core.o` is built under `CONFIG_TSM`, and shared guest code under `CONFIG_TSM_GUEST`.
- Integration role: shows the split between provider-specific guest drivers and shared TSM infrastructure.
- Study notes: note the symbol mismatch for TDX here vs `TDX_GUEST_DRIVER` in the subdir Kconfig; the subdir is entered via `CONFIG_INTEL_TDX_GUEST`, while the module object is controlled inside that subdir.

## `sources/bpf-next/drivers/virt/coco/arm-cca-guest/Kconfig`
- Purpose: defines the Arm CCA guest attestation driver option.
- Important configuration: `config ARM_CCA_GUEST`, `tristate`, depends on `ARM64`, selects `TSM_REPORTS`.
- Integration role: enables the Arm Realm attestation provider to plug into shared TSM report configfs.
- Risks/study notes: help text indicates user-visible function is attestation report retrieval from RMM.

## `sources/bpf-next/drivers/virt/coco/arm-cca-guest/Makefile`
- Purpose: builds `arm-cca-guest.o` when `CONFIG_ARM_CCA_GUEST` is enabled.
- Integration role: thin build hook for the Arm CCA provider.
- Study notes: no special composition; single-source module.

## `sources/bpf-next/drivers/virt/coco/arm-cca-guest/arm-cca-guest.c`
- Purpose: Arm CCA/Realm guest TSM provider that generates attestation tokens via RSI calls to the RMM.
- Important symbols: `struct arm_cca_token_info`, `arm_cca_attestation_init()`, `arm_cca_attestation_continue()`, `arm_cca_report_new()`, `arm_cca_tsm_ops`, `arm_cca_guest_init/exit()`.
- Dependencies/integration: depends on `asm/rsi.h`, `is_realm_world()`, SMP CPU affinity via `smp_call_function_single()`, and TSM registration with `tsm_report_register()`.
- Risks: token generation must stay on a single CPU; the code captures `smp_processor_id()` and repeatedly reschedules there. `ret` is returned from `arm_cca_report_new()` even on the success path without explicit initialization after the loop, so correctness depends on earlier call results remaining zero. Buffer size comes from firmware-returned `max_size`.
- Study notes: the bounce granule page is important because the final token buffer may be non-contiguous.

## `sources/bpf-next/drivers/virt/coco/efi_secret/Kconfig`
- Purpose: config entry for exposing EFI confidential-computing secret area via `securityfs`.
- Important configuration: `EFI_SECRET` depends on `EFI && (X86_64 || ARM64)`, selects `EFI_COCO_SECRET` and `SECURITYFS`.
- Integration role: targeted at guests where firmware injects secrets into the EFI secret area.
- Study notes: deletion semantics are part of the contract: deleting a file wipes memory.

## `sources/bpf-next/drivers/virt/coco/efi_secret/Makefile`
- Purpose: builds `efi_secret.o` for `CONFIG_EFI_SECRET`.
- Integration role: single-module build hook.
- Study notes: no extra composition.

## `sources/bpf-next/drivers/virt/coco/efi_secret/efi_secret.c`
- Purpose: maps the EFI confidential-computing secret area, parses its GUID/length-delimited layout, and exposes each secret entry as a `securityfs` file under `secrets/coco`.
- Important symbols: `struct efi_secret`, `struct secret_header`, `struct secret_entry`, `efi_secret_map_area()`, `efi_secret_securityfs_setup()`, `efi_secret_unlink()`, `wipe_memory()`, platform driver `efi_secret_driver`.
- Dependencies/integration: uses EFI config table `efi.coco_secret`, `memremap()` for metadata, `ioremap_encrypted()` for the secret payload, and `securityfs` for userspace exposure.
- Risks: parsing is defensive but bounded only by `EFI_SECRET_NUM_FILES` and reported lengths; removal wipes data and sets GUID to `NULL_GUID` in place; setup creates `secrets` and `coco` dirs but error cleanup relies on `securityfs_remove()` of the parent dentry tree.
- Study notes: this code is mostly format parsing plus secure deletion behavior; the packed on-memory structs matter.

## `sources/bpf-next/drivers/virt/coco/guest/Kconfig`
- Purpose: shared confidential-guest feature switches.
- Important configuration: `TSM_GUEST bool`; `TSM_REPORTS tristate` selects `TSM_GUEST` and `CONFIGFS_FS`; `TSM_MEASUREMENTS bool` selects `TSM_GUEST` and `CRYPTO_HASH_INFO`.
- Integration role: shared infrastructure for report providers and measurement-register export.
- Study notes: `TSM_REPORTS` is modular, `TSM_MEASUREMENTS` is bool-only.

## `sources/bpf-next/drivers/virt/coco/guest/Makefile`
- Purpose: builds shared guest TSM pieces.
- Important configuration: `tsm_report.o` is composed from `report.o`; `tsm-mr.o` is built under `CONFIG_TSM_MEASUREMENTS`.
- Integration role: separates generic report/configfs transport from measurement-register sysfs support.
- Study notes: naming implies `tsm_report.o` module binary differs from the single source filename.

## `sources/bpf-next/drivers/virt/coco/guest/report.c`
- Purpose: generic configfs-based TSM attestation report framework with one active provider and per-item cached report generation.
- Important symbols: global `provider`, `tsm_rwsem`, `struct tsm_report_state`, configfs attributes for `privlevel`, `service_provider`, `service_guid`, `inblob`, `outblob`, etc., `tsm_report_register/unregister()`, `tsm_report_read()`.
- Dependencies/integration: providers implement `struct tsm_report_ops`; configfs exposes `/config/tsm/report/...`; generation caching is tracked with `write_generation` and `read_generation`.
- Risks: single-provider global means backends are mutually exclusive; writes are rejected when generation arithmetic would wrap without a read; cached blob lifetime and invalidation are manual; configfs item count is used to block registration conflicts and warn on unregister with live items.
- Study notes: the critical flow is “userspace writes report descriptor fields -> reads `outblob`/others -> slow path calls provider -> subsequent reads hit cache until a write bumps generation”.

## `sources/bpf-next/drivers/virt/coco/guest/tsm-mr.c`
- Purpose: generic sysfs binary-attribute generator for TSM measurement registers with cached refresh and optional writable “extend” support.
- Important symbols: `struct tm_context`, `tm_digest_read()`, `tm_digest_write()`, `tsm_mr_create_attribute_group()`, `tsm_mr_free_attribute_group()`, MR flags such as `TSM_MR_F_LIVE`, `TSM_MR_F_WRITABLE`, `TSM_MR_F_NOHASH`.
- Dependencies/integration: consumes `struct tsm_measurements` and `struct tsm_measurement_register`; emits an attribute group typically attached to a device or miscdevice; traces via `trace/events/tsm_mr.h`.
- Risks: refresh staleness is tracked globally per context, not per MR; correctness assumes most architectures can refresh all MRs in one shot. Attribute names are synthesized and deduplicated manually.
- Study notes: the API contract is strict: live MRs need `refresh`, writable MRs need `write`, and hash-bearing names are exposed as `name:hashalgo`.

## `sources/bpf-next/drivers/virt/coco/pkvm-guest/Kconfig`
- Purpose: config entry for Arm pKVM protected guest support.
- Important configuration: `ARM_PKVM_GUEST bool`, depends on `ARM64 && DMA_RESTRICTED_POOL`.
- Integration role: enables guest-side hypercall plumbing for protected guests, including memory share/unshare helpers.
- Study notes: unlike several other coco drivers, this one does not select TSM features.

## `sources/bpf-next/drivers/virt/coco/pkvm-guest/Makefile`
- Purpose: builds `arm-pkvm-guest.o` under `CONFIG_ARM_PKVM_GUEST`.
- Integration role: single-object build hook.
- Study notes: no extra composition.

## `sources/bpf-next/drivers/virt/coco/pkvm-guest/arm-pkvm-guest.c`
- Purpose: initializes pKVM guest hypervisor services: memory share/unshare hooks and optional MMIO guard hook.
- Important symbols: `pkvm_granule`, `arm_smccc_do_one_page()`, `pkvm_set_memory_encrypted/decrypted()`, `mmio_guard_ioremap_hook()`, `pkvm_init_hyp_services()`.
- Dependencies/integration: depends on ARM SMCCC vendor hypercalls, `arm64_mem_crypt_ops_register()`, and `arm64_ioremap_prot_hook_register()`.
- Risks: hypercall failures in MMIO guard path are only `WARN_ON_ONCE`; service enablement is all-or-nothing based on availability checks; memory share/unshare walks by page and then by sub-page granule.
- Study notes: “encrypted” here maps to unshare/share hypercalls, so read semantics through `mem_encrypt` naming rather than generic crypto meaning.

## `sources/bpf-next/drivers/virt/coco/sev-guest/Kconfig`
- Purpose: config entry for AMD SEV guest driver.
- Important configuration: `SEV_GUEST tristate`, default `m`, depends on `AMD_MEM_ENCRYPT`, selects `TSM_REPORTS`.
- Integration role: enables SNP guest request device plus TSM report provider.
- Study notes: help text emphasizes PSP communication and attestation/reporting.

## `sources/bpf-next/drivers/virt/coco/sev-guest/Makefile`
- Purpose: builds `sev-guest.o` for `CONFIG_SEV_GUEST`.
- Integration role: single-object build hook.
- Study notes: no multi-file split despite broad functionality.

## `sources/bpf-next/drivers/virt/coco/sev-guest/sev-guest.c`
- Purpose: implements SEV-SNP guest request ioctls and a TSM report provider for SNP and optionally SVSM-backed attestation.
- Important symbols: `struct snp_guest_dev`, `get_report()`, `get_derived_key()`, `get_ext_report()`, `snp_guest_ioctl()`, `sev_report_new()`, `sev_svsm_report_new()`, `sev_tsm_report_ops`, `sev_guest_probe/remove()`.
- Dependencies/integration: uses PSP/SEV guest request plumbing (`snp_send_guest_request`, `snp_msg_*`), miscdevice `/dev/sev-guest`, TSM registration, optional SVSM attestation ABI, and `sockptr_t` to share code between ioctl and kernel callers.
- Risks: multiple sensitive buffer lifetimes and encryption-state transitions for shared certificate pages; error signaling mixes guest request transport errors with firmware status in response headers; `sev_tsm_report_ops.privlevel_floor` is mutated at probe time from runtime VMPCK selection.
- Study notes: there are two attestation backends in one provider: standard SNP extended report and SVSM service-based attestation chosen by `service_provider == "svsm"`.

## `sources/bpf-next/drivers/virt/coco/tdx-guest/Kconfig`
- Purpose: config entry for Intel TDX guest driver.
- Important configuration: `TDX_GUEST_DRIVER tristate`, depends on `INTEL_TDX_GUEST`, selects `TSM_REPORTS` and `TSM_MEASUREMENTS`.
- Integration role: combines TDX report generation with measurement-register exposure.
- Study notes: this is the only visible provider here selecting both shared TSM features.

## `sources/bpf-next/drivers/virt/coco/tdx-guest/Makefile`
- Purpose: builds `tdx-guest.o` under `CONFIG_TDX_GUEST_DRIVER`.
- Integration role: single-object build hook.
- Study notes: all report, quote, and MR logic is in one file.

## `sources/bpf-next/drivers/virt/coco/tdx-guest/tdx-guest.c`
- Purpose: TDX guest miscdevice and TSM provider. It exposes `TDG.MR.REPORT` via ioctl, exports measurement registers via sysfs, and generates attestation quotes via `GetQuote`.
- Important symbols: `tdx_report_buf`, `mr_lock`, `tdx_do_report()`, `tdx_do_extend()`, `tdx_mrs[]`, `tdx_measurements`, `tdx_mr_init/deinit()`, `quote_data`, `quote_lock`, `tdx_report_new()`, `tdx_guest_init/exit()`.
- Dependencies/integration: uses TDX module calls/hypercalls, shared TSM report and MR frameworks, miscdevice groups for measurement attributes, and decrypted shared quote buffer memory via `set_memory_decrypted()`.
- Risks: quote path blocks globally on `quote_lock` and refuses new requests if a prior timed-out request left the buffer `IN_FLIGHT`; measurement-register definitions initially store offsets and are patched in-place to pointers at init, which is subtle and stateful; quote cert-chain parsing is explicitly TODO.
- Study notes: there are two independent serialization domains: `mr_lock` for report/extend and `quote_lock` for quote generation.

## `sources/bpf-next/drivers/virt/coco/tsm-core.c`
- Purpose: provides the `tsm` device class and registration API for TSM devices, with optional PCI/TSM integration.
- Important symbols: `struct tsm_dev`, `tsm_register()`, `tsm_unregister()`, `find_tsm_dev()`, `alloc_tsm_dev()`, `tsm_register_pci_or_reset()`, `tsm_class`, `tsm_ida`.
- Dependencies/integration: depends on `pci_tsm_register()/unregister()` and emits `KOBJ_CHANGE` when PCI/TSM ops become available.
- Risks: lifetime is device-model-driven; callers must treat returned `tsm_dev` as reference-managed. `find_tsm_dev()` uses `class_find_device()` but this file does not show a paired put helper; that is presumably external in headers.
- Study notes: this is infrastructure, not attestation logic; it standardizes discovery and userspace notification.

## `sources/bpf-next/drivers/virt/fsl_hypervisor.c`
- Purpose: Freescale hypervisor management driver exposing partition control ioctls, doorbell event delivery, shutdown handling, and failover notifications.
- Important symbols: ioctl handlers (`ioctl_restart/status/start/stop/memcpy/doorbell/dtprop`), doorbell queue machinery (`struct doorbell_queue`, `fsl_hv_read/poll/open/close`), ISR set (`fsl_hv_isr`, `fsl_hv_state_change_isr/thread`, `fsl_hv_shutdown_isr`), notifier APIs `fsl_hv_failover_register/unregister()`.
- Dependencies/integration: uses Freescale hypercalls from `asm/fsl_hcalls.h`, device tree discovery of doorbell nodes, miscdevice `fsl-hv`, and blocking notifier chain for state-change consumers.
- Risks: `ioctl_memcpy()` pins user pages and constructs an aligned SG list manually; correctness depends on page-count/offset math. Doorbell queues are fixed-size ring buffers and silently drop events when full. IRQ setup is DT-driven and tolerant of malformed nodes by skipping them.
- Study notes: this driver has both userspace ABI and kernel callback surfaces; the most unusual part is using a read interface as a stream of doorbell IDs.

## `sources/bpf-next/drivers/virt/nitro_enclaves/Kconfig`
- Purpose: config for Amazon Nitro Enclaves support and its KUnit tests.
- Important configuration: `NITRO_ENCLAVES tristate` depends on `(ARM64 || X86) && HOTPLUG_CPU && PCI && SMP`; `NITRO_ENCLAVES_MISC_DEV_TEST` depends on `NITRO_ENCLAVES && KUNIT=y`.
- Integration role: base driver plus optional unit test coverage for misc-device helpers.
- Study notes: CPU hotplug is a hard dependency because CPUs are offlined into the enclave pool.

## `sources/bpf-next/drivers/virt/nitro_enclaves/Makefile`
- Purpose: builds Nitro Enclaves driver from `ne_pci_dev.o` and `ne_misc_dev.o`.
- Integration role: clear split between PCI transport/device control and miscdevice/userspace enclave lifecycle logic.
- Study notes: KUnit test source is included from `ne_misc_dev.c`, not as a separate object.

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.c`
- Purpose: main Nitro Enclaves userspace control plane. It manages the CPU pool, creates per-enclave anon-inode fds, assigns vCPUs and memory regions, starts enclaves, and handles enclave cleanup/events.
- Important symbols: miscdevice `nitro_enclaves`, kernel param `ne_cpus`, CPU-pool helpers (`ne_setup_cpu_pool()`, `ne_teardown_cpu_pool()`, `ne_get_cpu_from_cpu_pool()`), enclave ioctls (`NE_ADD_VCPU`, `NE_GET_IMAGE_LOAD_INFO`, `NE_SET_USER_MEMORY_REGION`, `NE_START_ENCLAVE`), lifecycle helpers (`ne_create_vm_ioctl()`, `ne_enclave_release()`), memory-region merge helper `ne_merge_phys_contig_memory_regions()`.
- Dependencies/integration: depends heavily on `ne_pci_dev` command transport, CPU hotplug, hugetlb pages, NUMA topology, vsock CID rules, and per-enclave state defined in `ne_misc_dev.h`.
- Risks: CPU pool management is invasive and failure-prone because it offlines CPUs and later reconstructs availability; user memory mapping trusts hugetlb pages and merges contiguous physical ranges before sending `SLOT_ADD_MEM`; some error paths intentionally leak already-added hypervisor state rather than trying partial rollback; lock ordering between enclave and global enclave list is explicitly important.
- Study notes: the file combines three domains: CPU pool topology policy, enclave resource ABI, and cleanup/state propagation. The core invariant is “enclaves consume whole cores from a single NUMA node”.

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev.h`
- Purpose: shared internal declarations for Nitro Enclaves miscdevice side.
- Important symbols: `struct ne_mem_region`, `struct ne_enclave`, `enum ne_state`, `struct ne_devs`, global `ne_devs`.
- Integration role: `ne_enclave` is the cross-file state carrier between ioctl paths, event handling, and PCI callbacks.
- Risks/study notes: comments document the invariants worth tracking in code: `threads_per_core` models whole-core ownership, `vcpu_ids` tracks actually donated CPUs, and `state` uses `U16_MAX` for stopped.

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_misc_dev_test.c`
- Purpose: KUnit coverage for physical contiguous-memory-region merging logic.
- Important symbols: `phys_regions_test_cases[]`, `ne_misc_dev_test_merge_phys_contig_memory_regions()`, `kunit_test_suite(ne_misc_dev_test_suite)`.
- Dependencies/integration: directly exercises `ne_merge_phys_contig_memory_regions()` from the C file via inclusion-based test build.
- Risks/study notes: coverage is narrowly targeted but useful because that helper feeds enclave memory-region batching; tests emphasize alignment validation and tail-merge behavior only.

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.c`
- Purpose: Nitro Enclaves PCI transport driver. It owns MMIO command submission/reply retrieval, MSI-X setup, out-of-band event delivery, and registration of the miscdevice once the PCI device is ready.
- Important symbols: `ne_do_request()`, `ne_submit_request()`, `ne_wait_for_reply()`, `ne_reply_handler()`, `ne_event_handler()`, `ne_event_work_handler()`, `ne_setup_msix()/ne_teardown_msix()`, `ne_pci_dev_enable/disable()`, `ne_pci_probe/remove/shutdown()`.
- Dependencies/integration: uses PCI BAR MMIO protocol from `ne_pci_dev.h`, global `ne_devs`, reply waitqueue plus `cmd_reply_avail`, and workqueue-based scanning of enclave states.
- Risks: all commands are serialized on one mutex and one reply flag, so concurrency is intentionally collapsed; event work queries every running enclave on each event; shutdown and remove paths duplicate substantial teardown logic; interrupt-driven reply protocol assumes one outstanding request at a time.
- Study notes: this is effectively the device RPC layer for the higher-level miscdevice logic.

## `sources/bpf-next/drivers/virt/nitro_enclaves/ne_pci_dev.h`
- Purpose: Nitro Enclaves PCI protocol/header definitions.
- Important symbols: device IDs/BAR/register offsets, MSI-X vector numbers, `enum ne_pci_dev_cmd_type`, all request/reply payload structs, `struct ne_pci_dev`, `ne_do_request()`, `extern struct pci_driver ne_pci_driver`.
- Integration role: documents the MMIO ABI between guest driver and Nitro hypervisor-backed PCI device.
- Risks/study notes: fixed 240-byte send/receive payload windows constrain request sizes; `struct ne_pci_dev_cmd_reply` multiplexes fields across commands, so callers must interpret fields by command context.

## `sources/bpf-next/drivers/virt/vboxguest/Kconfig`
- Purpose: config entry for VirtualBox guest integration driver.
- Important configuration: `VBOXGUEST tristate`, depends on `(ARM64 || X86 || COMPILE_TEST) && PCI && INPUT && HAS_IOPORT`.
- Integration role: enables guest integration services and IPC needed by `vboxfs`; help text recommends also enabling `VBOXVIDEO`.
- Study notes: this is only build metadata in the provided subset.

## `sources/bpf-next/drivers/virt/vboxguest/Makefile`
- Purpose: build composition for the VirtualBox guest driver.
- Important configuration: module `vboxguest.o` is linked from `vboxguest_linux.o`, `vboxguest_core.o`, and `vboxguest_utils.o`.
- Integration role: shows the driver is split into Linux glue, core logic, and utilities, though those sources are not in the prompt.
- Study notes: only build structure is visible here.
