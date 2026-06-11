## `sources/bpf-next/drivers/crypto/ccp/ccp-ops.c`
- Purpose: core CCP command execution layer. It validates per-engine requests, marshals scatterlists/DMA workareas into hardware-friendly buffers, loads/stores SB slots, and dispatches to `vdata->perform->{aes,xts_aes,des3,sha,rsa,passthru,ecc}` via `ccp_run_cmd()`.
- Important symbols: SG/DM helpers (`ccp_init_sg_workarea`, `ccp_update_sg_workarea`, `ccp_init_dm_workarea`, `ccp_set_dm_area`, reverse-copy helpers), data-path helpers (`ccp_prepare_data`, `ccp_process_data`), SB copy wrappers, and engine entrypoints like `ccp_run_aes_cmd`, `ccp_run_sha_cmd`, `ccp_run_rsa_cmd`. `CCP_NEW_JOBID()` only generates IDs on v3 devices.
- Dependencies/integration: tightly coupled to `struct ccp_cmd_queue`, `struct ccp_cmd`, `struct ccp_op`, DMA APIs, scatterwalk/scatterlist helpers, crypto constants, and device-version-specific `perform` callbacks exposed by CCP vdata. This is the point where generic crypto requests become hardware operations.
- Risks: heavy endianness/SB-layout sensitivity; many code paths rely on exact block-size rounding, in-place SG detection via `sg_virt()`, and manual context packing/unpacking. Reverse-byte helpers use XOR-swap, which is correct here but brittle. Error handling often depends on `cmd_q->cmd_error` side effects from lower layers.
- Study notes: read the common SG/DM preparation helpers first, then one engine path at a time. SHA and GCM paths are the most instructive because they show context restore, multi-phase operations, and finalization/tag handling.

## `sources/bpf-next/drivers/crypto/ccp/dbc.c`
- Purpose: userspace-facing Dynamic Boost Control support over PSP, exposing `/dev/dbc` and translating ioctls into PSP mailbox or platform-access commands.
- Important symbols: `error_codes[]` maps PSP status codes to Linux errno; `send_dbc_cmd()` selects extended mailbox vs platform access and remaps `-EIO` based on `*dbc_dev->result`; `dbc_ioctl()` handles `DBCIOCNONCE`, `DBCIOCUID`, and `DBCIOCPARAM`.
- Dependencies/integration: depends on `psp_get_master_device()`, `psp_extended_mailbox_cmd()`, `psp_send_platform_access_msg()`, `uapi/linux/psp-dbc.h`, and the mailbox layout abstracted by `struct psp_dbc_device`. `dbc_dev_init()` probes availability by issuing `GET_NONCE`.
- Risks: ioctl paths use a shared mailbox buffer guarded by `ioctl_mutex`; correctness depends on `payload_size/result/payload` pointers being set to the right header flavor. Unsupported parameter indices fall through to `-EINVAL`.
- Study notes: compare `send_dbc_cmd_thru_ext()` vs `send_dbc_cmd_thru_pa()` to see how the same payload structure is multiplexed across two PSP transport mechanisms.

## `sources/bpf-next/drivers/crypto/ccp/dbc.h`
- Purpose: internal definitions for PSP DBC support.
- Important symbols: `struct psp_dbc_device` stores PSP/device pointers, a union mailbox buffer, ioctl serialization mutex, miscdevice, and transport-abstraction fields (`use_ext`, `header_size`, `payload_size`, `result`, `payload`). `union dbc_buffer` overlays `psp_request` and `psp_ext_request`.
- Dependencies/integration: bridges `psp-dev.h` with `uapi/linux/psp-dbc.h` and platform-access / miscdevice infrastructure.
- Risks: the `void *payload` plus header-pointer indirection is flexible but type-light; callers must keep header selection consistent with `use_ext`.
- Study notes: this header explains why `dbc.c` can share almost all logic between extended mailbox and platform-access paths.

## `sources/bpf-next/drivers/crypto/ccp/hsti.c`
- Purpose: exposes PSP security attributes through sysfs and, when needed, populates them via a platform-access HSTI query.
- Important symbols: `security_attribute_show()` macro generates readonly sysfs attributes backed by `psp->capability` bitfields; `psp_security_attr_group` gates visibility on `security_reporting`; `psp_populate_hsti()` issues `PSP_CMD_HSTI_QUERY` and ORs returned bits into `capability.raw`.
- Dependencies/integration: depends on `struct psp_device`, `psp_send_platform_access_msg()`, and the capability bitfield layout in `psp-dev.h`. `psp_init_hsti()` is called during PSP init after platform access is available.
- Risks: raw bit insertion uses `PSP_CAPABILITY_PSP_SECURITY_OFFSET`; any mismatch with firmware bit layout would silently misreport attributes. Sysfs values are only present when `security_reporting` is set.
- Study notes: useful for understanding how PSP capability bits are extended at runtime, not just read from the hardware feature register.

## `sources/bpf-next/drivers/crypto/ccp/hsti.h`
- Purpose: minimal internal interface for HSTI support.
- Important symbols: exports `psp_security_attr_group` and `psp_init_hsti()`.
- Dependencies/integration: consumed by `sp-pci.c` for sysfs grouping and by `psp-dev.c` during PSP initialization.
- Risks: none in this file beyond relying on `struct psp_device` from included headers.
- Study notes: this header is a thin contract; the real behavior is entirely in `hsti.c`.

## `sources/bpf-next/drivers/crypto/ccp/platform-access.c`
- Purpose: implements PSP platform-access mailbox and doorbell transports, including readiness polling, command submission, and status decoding.
- Important symbols: `wait_cmd()` polls for `PSP_CMDRESP_RESP`; `psp_send_platform_access_msg()` writes request-buffer physical addresses, triggers a command, validates the mailbox still points at the same request, and maps firmware status to `req->header.status`; `psp_ring_platform_doorbell()` handles the simpler doorbell path.
- Dependencies/integration: depends on master PSP discovery, hardware register offsets in `platform_access_vdata`, `struct psp_request`, and two mutexes in `psp_platform_access_device`. Exported helpers are reused by DBC and HSTI.
- Risks: concurrent access is serialized per transport, but success depends on firmware honoring the same request-buffer address. Returning `-EIO` for any nonzero status pushes detailed interpretation to callers.
- Study notes: this file is the generic PSP transport layer for newer platform-management features; read it before DBC/HSTI.

## `sources/bpf-next/drivers/crypto/ccp/platform-access.h`
- Purpose: internal state definition for PSP platform-access support.
- Important symbols: `struct psp_platform_access_device` holds device/PSP pointers, register vdata, mailbox/doorbell mutexes, and opaque platform access data.
- Dependencies/integration: tied to `psp-dev.h` and `linux/psp-platform-access.h`; init/destroy are called from PSP lifecycle code.
- Risks: `platform_access_data` is opaque and unused here; future users must manage ownership carefully.
- Study notes: the presence of separate `mailbox_mutex` and `doorbell_mutex` mirrors the two command paths implemented in `platform-access.c`.

## `sources/bpf-next/drivers/crypto/ccp/psp-dev.c`
- Purpose: main PSP subdevice lifecycle and mailbox plumbing. It allocates `struct psp_device`, reads capability bits, wires interrupts, initializes subfeatures (SEV, TEE, SFS, platform access, DBC, HSTI), and exposes master-device lookup.
- Important symbols: `psp_mailbox_command()` is the base mailbox submission routine; `psp_extended_mailbox_cmd()` wraps extended commands; `psp_get_capability()` seeds `capability.raw`; `psp_init()` orders subdevice initialization; `psp_dev_init()`/`psp_dev_destroy()` manage lifecycle.
- Dependencies/integration: depends on `sp_device` hooks for master selection and IRQ registration, hardware register offsets from `psp_vdata`, and submodules `sev`, `tee`, `sfs`, `platform-access`, `dbc`, `hsti`.
- Risks: init ordering matters, especially platform access before DBC and HSTI after platform access. On failure, some unwind paths are shallow; the caller relies on subdevice init functions to keep partial state safe.
- Study notes: this is the PSP hub. Follow `psp_dev_init()` to understand which features are optional, capability-gated, or register-layout-gated.

## `sources/bpf-next/drivers/crypto/ccp/psp-dev.h`
- Purpose: central PSP driver types, capability bitfield definitions, mailbox command enums, and extended-request structures.
- Important symbols: `union psp_cap_register` defines feature/security bits; `struct psp_device` aggregates vdata, I/O base, mailbox mutex, subdevice pointers, and cached capabilities; `enum psp_cmd` includes `PSP_CMD_TEE_EXTENDED_CMD`; `struct psp_ext_req_buffer_hdr` / `struct psp_ext_request` define the extended mailbox ABI.
- Dependencies/integration: shared by most PSP-related files. Also aliases dynamic boost / SFS subcommands onto platform UAPI enums.
- Risks: `struct psp_ext_request` stores `void *buf` inside a packed struct; layout assumptions matter for firmware-facing buffers. Capability bit positions must match hardware/firmware encoding exactly.
- Study notes: this header is the best reference for the PSP-side software model used across the subtree.

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.c`
- Purpose: low-level SEV-TIO implementation for device security management and SPDM bounce handling using PSP SEV commands plus SLA-addressed buffers.
- Important symbols: SLA helpers (`make_sla`, `sla_alloc`, `sla_free`, `sla_buffer_map`, `sla_expand`), SPDM buffer/object helpers (`sla_to_dobj_*`, `dobj_response_init`), command wrappers (`sev_tio_do_cmd`, `sev_tio_continue`, `sev_tio_dev_create/connect/disconnect/reclaim`, `sev_tio_init_locked`).
- Dependencies/integration: depends on SNP page-state APIs (`rmp_make_private`, `snp_reclaim_pages`, `snp_alloc_firmware_page`), generic SEV command execution (`sev_do_cmd`, `__sev_do_cmd_locked`), DOE/SPDM object formats, and `struct tsm_dsm_tio`.
- Risks: memory ownership/state transitions are complex: some SLA buffers are firmware-owned, some host-owned, some vmapped scatter buffers. `spdm_ctrl_alloc()` appears to test `dev_data->dev_ctx` instead of `output` in its allocation failure clause, so careful review of that condition is warranted. Expansion/retry logic depends on firmware return codes.
- Study notes: separate the concepts of SLA addressing, SPDM data-object packaging, and SEV command orchestration; otherwise the file is easy to get lost in.

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tio.h`
- Purpose: SEV-TIO internal ABI/types shared between the TIO command layer and the generic PCI TSM integration.
- Important symbols: `struct sla_addr_t` bitfield encoding, `struct tsm_spdm`, `struct tsm_dsm_tio`, `struct tio_dsm`, SPDM data-object IDs/header, and `struct sev_tio_status` returned by `TIO_STATUS`.
- Dependencies/integration: used by both `sev-dev-tio.c` and `sev-dev-tsm.c`; pulls in PCI TSM/IDE and UAPI SEV definitions.
- Risks: packed bitfields in `sla_addr_t` are ABI-critical; any compiler/layout mismatch would be catastrophic.
- Study notes: the status structure documents firmware-advertised buffer size ranges, which drive most allocations in the TIO path.

## `sources/bpf-next/drivers/crypto/ccp/sev-dev-tsm.c`
- Purpose: binds SEV-TIO to the generic PCI TSM/IDE framework, handling PF0 probing, SPDM exchange through DOE, IDE stream lifecycle, and connect/disconnect sequencing.
- Important symbols: `sev_tio_spdm_cmd()` loops between PSP TIO commands and PCI DOE responses; stream helpers (`stream_alloc/setup/enable/register/...`); `dsm_connect()` and `dsm_disconnect()` orchestrate IDE setup and SEV-TIO device session establishment.
- Dependencies/integration: depends on `sev-dev-tio.*`, PCI TSM/IDE APIs, DOE mailbox presence, and `sev_device->tsmdev`. `sev_tsm_init_locked()` registers a `tsm_dev` only after `sev_tio_init_locked()` succeeds.
- Risks: error unwind is multi-stage and touches firmware state plus IDE stream state. The code assumes traffic class 0 must be present. It also forces CFG/TEE settings on root/device IDE config, which is deliberate but invasive.
- Study notes: this is the integration layer, not the firmware protocol layer. Track `dsm_connect()` for the full end-to-end bring-up path.

## `sources/bpf-next/drivers/crypto/ccp/sev-dev.c`
- Purpose: main SEV/SEV-ES/SEV-SNP userspace and firmware control plane. It manages `/dev/sev`, PSP command submission, SNP page-state handling, INIT/SHUTDOWN, firmware update, legacy-command buffer mediation under SNP, HV-fixed pages, and several ioctl services.
- Important symbols: global `sev_cmd_mutex`; command path `__sev_do_cmd_locked()`/`sev_do_cmd()`; SNP helpers (`snp_reclaim_pages`, `rmp_mark_pages_firmware`, legacy `cmd_buf_desc` mapping, HV-fixed list management); init/shutdown flows (`__sev_snp_init_locked`, `__sev_platform_init_locked`, `__sev_snp_shutdown_locked`); ioctl handlers for platform status, cert/key flows, GET_ID, SNP config/commit/VLEK.
- Dependencies/integration: depends on `psp_master`, PSP register vdata, x86 SEV/SNP helpers, firmware loading, iomem/e820 walking, panic notifiers, TIO init via `sev_tsm_init_locked()`, and exported interfaces consumed elsewhere in the kernel.
- Risks: this file mixes ioctl ABI, firmware protocols, memory-encryption page-state transitions, and lifecycle state machines. The SNP legacy-command compatibility path is especially delicate because it may allocate bounce buffers, rewrite command-buffer physical pointers, and transition multiple page states around a single firmware call.
- Study notes: read in layers: command transport, platform init/shutdown, SNP page-state helpers, then ioctl entrypoints. The `cmd_buf_desc` logic is central to understanding how legacy SEV commands still work after SNP init.

## `sources/bpf-next/drivers/crypto/ccp/sev-dev.h`
- Purpose: internal SEV driver state and exported helper declarations.
- Important symbols: `SEV_CMDRESP_*` bit masks, `struct sev_misc_dev`, `struct sev_device` with command buffers, cached platform/SNP status, feature info, TSM state, and waitqueue/IRQ state.
- Dependencies/integration: shared across SEV implementation files and by the parent PSP/SP code. Declares exported helpers for firmware commands, TIO, and HV-fixed page allocation.
- Risks: dual command buffers (`cmd_buf`, `cmd_buf_backup`) support limited recursion only; callers must respect that constraint through `__sev_do_cmd_locked()`.
- Study notes: this header is a concise map of what SEV runtime state the driver actually persists.

## `sources/bpf-next/drivers/crypto/ccp/sfs.c`
- Purpose: exposes Seamless Firmware Servicing via `/dev/sfs`, using the PSP extended mailbox and a preallocated 2 MiB HV-fixed command buffer.
- Important symbols: `send_sfs_cmd()`, `send_sfs_get_fw_versions()`, `send_sfs_update_package()`, `sfs_ioctl()`, `sfs_dev_init()`. `SFS_MAX_PAYLOAD_SIZE` and fixed 2 MiB command buffer sizing are hard limits.
- Dependencies/integration: depends on `psp_extended_mailbox_cmd()`, SNP HV-fixed page allocator (`snp_alloc_hv_fixed_pages()`), memory-attribute switching (`set_memory_uc/wb`), firmware loading, and SFS UAPI types.
- Risks: command buffer must stay uncacheable and HV-fixed; cleanup correctness matters. Update payload names are sanitized only by requiring NUL termination before building `"amd/%s"`. Package size must fit the preallocated buffer.
- Study notes: this is a good example of a PSP feature that requires special memory attributes and a fixed physical layout rather than transient kmalloc buffers.

## `sources/bpf-next/drivers/crypto/ccp/sfs.h`
- Purpose: internal types for SFS support.
- Important symbols: `struct sfs_misc_dev`, packed `struct sfs_command` with extended-command header plus embedded first-page buffer and flexible payload area, and `struct sfs_device`.
- Dependencies/integration: couples SFS to PSP extended mailbox headers and SEV HV-fixed memory handling.
- Risks: `struct sfs_command` layout is firmware-facing; the flexible array assumes the backing allocation is much larger than one page.
- Study notes: the split between `buf[]` and `sfs_buffer[]` mirrors SFS commands where the first page holds control/status and the following area holds firmware payload.

## `sources/bpf-next/drivers/crypto/ccp/sp-dev.c`
- Purpose: top-level secure processor core that tracks all SP instances, dispatches shared IRQs, and coordinates CCP/PSP subdevice init/destroy/suspend/resume.
- Important symbols: global `sp_units` list with `sp_unit_lock`; shared IRQ wrapper `sp_irq_handler()`; `sp_request_{ccp,psp}_irq()` and matching frees; `sp_init()`/`sp_destroy()`; `sp_get_psp_master_device()`; module init/exit path dispatching PCI or platform drivers.
- Dependencies/integration: sits above CCP and PSP subdrivers and relies on bus-specific code to populate `sp_device` fields and master-device callbacks.
- Risks: `sp_get_psp_master_device()` takes a write lock while only reading list state, which is unusual but intentional here; shared-IRQ registration/free logic depends on both subdevices clearing handler pointers correctly.
- Study notes: this file is the framework glue. It is small but necessary for understanding why PSP/CCP can share one PCI function and sometimes one IRQ.

## `sources/bpf-next/drivers/crypto/ccp/sp-dev.h`
- Purpose: common device-model definitions for SP/CCP/PSP variants across PCI and platform buses.
- Important symbols: feature flags/macros (`PLATFORM_FEATURE_*`, `PSP_FEATURE()`), vdata structs (`ccp_vdata`, `sev_vdata`, `tee_vdata`, `platform_access_vdata`, `psp_vdata`, `sp_dev_vdata`), and `struct sp_device`.
- Dependencies/integration: consumed nearly everywhere in this subtree; it defines the register-offset/configuration tables that bus code binds to hardware IDs.
- Risks: the design relies heavily on function-pointer/vdata correctness; a wrong table entry routes the whole driver to wrong register offsets or unsupported feature flags.
- Study notes: read this header alongside `sp-pci.c` and `sp-platform.c` to understand how hardware generations are described.

## `sources/bpf-next/drivers/crypto/ccp/sp-pci.c`
- Purpose: PCI bus driver for AMD Secure Processor devices. It identifies hardware variants, maps BARs, sets DMA masks, acquires MSI-X/MSI, selects the master PSP device, and publishes PSP-related sysfs groups.
- Important symbols: MSI helpers, master-selection logic (`psp_set_master`, `psp_get_master`, `psp_clear_master`), firmware/security sysfs groups, generation-specific `psp_vdata` tables, `dev_vdata[]`, and `sp_pci_table[]`.
- Dependencies/integration: ties PCI IDs to `sp_dev_vdata`, then into `sp_init()`. Sysfs uses `psp_security_attr_group` and local firmware-version attributes. PSP/TEE/platform-access register layouts are encoded here.
- Risks: the register-offset tables are the hardware truth for many generations; bad mappings would silently break mailbox or sysfs behavior. Master-device choice is based on domain/bus/slot/function ordering.
- Study notes: this is the main hardware-configuration file for x86 platforms. The vdata tables are worth studying as a compact compatibility matrix.

## `sources/bpf-next/drivers/crypto/ccp/sp-platform.c`
- Purpose: platform-bus variant of the SP driver, primarily for non-PCI deployments with CCP support.
- Important symbols: minimal `dev_vdata[]`, ACPI/OF match tables, platform IRQ discovery, DMA coherency handling via `axcache`, and `sp_platform_probe/remove/suspend/resume`.
- Dependencies/integration: uses the common `sp_device` framework and only wires CCP-visible pieces in the provided vdata.
- Risks: much simpler than PCI, but depends on firmware/DT/ACPI describing IRQ count and MMIO resources correctly.
- Study notes: this file shows how little of the framework is bus-specific once `sp_device` and vdata are populated.

## `sources/bpf-next/drivers/crypto/ccp/tee-dev.c`
- Purpose: implements the AMD TEE host interface using a shared ring buffer between host and PSP Trusted OS.
- Important symbols: ring lifecycle (`tee_alloc_ring`, `tee_init_ring`, `tee_destroy_ring`), mailbox init/destroy commands, ring submission (`tee_submit_cmd`), completion polling (`tee_wait_cmd_completion`), and exported `psp_tee_process_cmd()`.
- Dependencies/integration: depends on base PSP mailbox commands (`PSP_CMD_TEE_RING_INIT/DESTROY`), TEE-specific register offsets from `tee_vdata`, and master PSP lookup. The ring buffer is physical-address based, not DMA-address based.
- Risks: `psp_dead` is a file-global kill switch; a timeout or mailbox failure disables further TEE use. Ring-full polling is coarse and completion polling is time-based rather than interrupt-driven.
- Study notes: this is a separate transport model from the mailbox-based features. The host writes commands into a circular 1024-byte-entry ring and the firmware mutates entries in place.

## `sources/bpf-next/drivers/crypto/ccp/tee-dev.h`
- Purpose: internal ABI for the TEE ring-buffer transport.
- Important symbols: timeout and buffer-size constants, `struct tee_init_ring_cmd`, `struct ring_buf_manager`, `struct psp_tee_device`, command/response state enums, and packed `struct tee_ring_cmd` of fixed 1024-byte size.
- Dependencies/integration: shared by `tee-dev.c` and consumers of exported TEE APIs.
- Risks: fixed-size packed ring entry layout is protocol-critical; `MAX_BUFFER_SIZE` is derived from that 1024-byte total.
- Study notes: the header clearly documents the ring protocol state machine used by `psp_tee_process_cmd()`.

## `sources/bpf-next/drivers/crypto/ccree/Makefile`
- Purpose: build manifest for the unrelated `ccree` crypto driver, selecting object composition based on Kconfig.
- Important symbols/configuration: `obj-$(CONFIG_CRYPTO_DEV_CCREE) := ccree.o`; base objects are `cc_driver.o cc_buffer_mgr.o cc_request_mgr.o cc_cipher.o cc_hash.o cc_aead.o cc_sram_mgr.o`; optional objects are gated by `CONFIG_CRYPTO_FIPS`, `CONFIG_DEBUG_FS`, and `CONFIG_PM`.
- Dependencies/integration: standard kernel kbuild aggregation; no code logic here, but it defines feature-dependent link composition.
- Risks: none beyond normal Kconfig/build coupling.
- Study notes: included in this work item but separate from the AMD CCP/PSP code; useful only for build-scope awareness.
