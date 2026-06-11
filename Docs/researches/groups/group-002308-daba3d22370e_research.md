## `sources/bpf-next/drivers/misc/mei/mei_dev.h`
- Purpose: central internal header for the Intel MEI core; defines device/client state machines, core structs, hardware ops ABI, queue limits, timeout storage, and helper inlines used by multiple transport backends.
- Important symbols: `enum file_state`, `enum mei_dev_state`, `enum mei_dev_pxp_mode`, `enum mei_cb_file_ops`, `enum mei_pg_event`, `enum mei_pg_state`; core objects `struct mei_cl`, `struct mei_me_client`, `struct mei_cl_cb`, `struct mei_hw_ops`, `struct mei_device`.
- Important configuration/state: `MEI_CLIENTS_MAX`, `MEI_MAX_OPEN_HANDLE_COUNT`, TX queue limits, `MEI_FW_STATUS_MAX`, `MEI_MAX_FW_VER_BLOCKS`; `struct mei_device` carries protocol feature bits (`hbm_f_*`), runtime PM / PG state, work items, client maps, DMA ring descriptors, timeouts, and flexible hardware-private tail `hw[]`.
- Dependencies: Linux char-dev/poll/file infrastructure, MEI UAPI and bus headers, plus local `hw.h` and `hbm.h`; hardware-specific drivers fill `struct mei_hw_ops`.
- Integration role: this is the contract between MEI core logic and transport-specific implementations such as PCI ME/TXE/CSC and VSC; the inline wrappers (`mei_hw_reset()`, `mei_write_message()`, `mei_read_hdr()`, etc.) are the narrow call surface used by core code.
- Risks: many state fields are lock-sensitive (`device_lock`, `rd_completed_lock`, wait queues, bitmaps); inconsistent use of `dev->ops` or mis-sized buffers around slot conversion helpers can corrupt protocol framing; `kind` string comparisons gate behavior for GSC/GSCFI; `hw[]` means allocation size must match backend private struct size.
- Study notes: trace `mei_device_init()`, `mei_register()`, `mei_start()/restart()/stop()`, interrupt handlers, and `mei_cl_*` send/receive paths to understand how this state is exercised.

## `sources/bpf-next/drivers/misc/mei/mei_lb.c`
- Purpose: MEI client-bus driver for Intel “Late Binding” firmware upload/update, exposing `intel_lb_component_ops` to another Intel graphics-side component.
- Important symbols: v1 protocol constants `INTEL_LB_CMD/INTEL_LB_RSP`, v2 constants `MEI_LB2_CMD`, `MEI_LB2_FLAG_FST_CHUNK`, `MEI_LB2_FLAG_LST_CHUNK`; wire structs `mei_lb_req/rsp` and `mei_lb2_req/rsp`; entrypoints `mei_lb_push_payload_v1/v2()` and dispatcher `mei_lb_push_payload()`.
- Dependencies: MEI client bus send/recv APIs, DRM Intel component interfaces (`i915_component.h`, `intel_lb_mei_interface.h`), MKHI definitions from `mkhi.h`, PCI/device topology helpers.
- Integration role: binds as a MEI client driver on UUIDs `MEI_GUID_MKHI` and `MEI_GUID_LB`, then registers a component master so an Intel GPU-side requester can call `.push_payload`.
- Response handling: v1 validates MKHI group/command/result and supports short error replies; v2 validates transport header flags/status and chunks payloads to `mei_cldev_mtu(cldev)`.
- Risks: v2 uses repeated synchronous request/reply per chunk, so MTU assumptions and chunk flag correctness matter; response size may be shorter than full structs by design; the UUID check uses raw `memcmp()` on `uuid_le`; `payload + sent_data` relies on GNU `void *` arithmetic style.
- Study notes: compare component matching logic with `mei_pxp.c`; it distinguishes standalone PCI MEI devices from auxiliary-parent MEI devices by walking device parentage.

## `sources/bpf-next/drivers/misc/mei/mkhi.h`
- Purpose: small protocol header for MKHI messages used by MEI-side firmware services.
- Important symbols: group IDs and commands such as `MKHI_FWCAPS_GROUP_ID`, `MKHI_GEN_GET_FW_VERSION_CMD`, `MKHI_GROUP_ID_GFX`, `MKHI_GFX_MEMORY_READY_CMD_REQ`; packed wire structs `mkhi_msg_hdr`, `mkhi_msg`, `mkhi_fwcaps`, `mkhi_gfx_mem_ready`.
- Dependencies: only Linux integer types; intended to be embedded by other MEI code.
- Integration role: shared protocol definition for modules like `mei_lb.c` and likely other graphics/security flows that talk to firmware over MKHI.
- Risks: packed on-wire structs mean endianness and size assumptions are explicit; callers must fill reserved fields and convert multi-byte members with `cpu_to_le*()` where required.
- Study notes: the GFX group (`0x30`) is the relevant namespace for late binding and graphics-related MEI exchanges in this subset.

## `sources/bpf-next/drivers/misc/mei/pci-csc.c`
- Purpose: PCI transport driver for MEI on CSC platforms, with only HECI2 exposed from a device containing both HECI1 and HECI2.
- Important symbols: `MEI_CSC_HECI2_OFFSET`, `mei_csc_probe()`, `mei_csc_read_fws()`, suspend/runtime-PM callbacks, `mei_csc_pm_ops`.
- Dependencies: MEI core (`mei_dev.h`), ME hardware backend helpers (`client.h`, `hw-me-regs.h`, `hw-me.h`), PCI, DMA API, runtime PM, IRQ threading.
- Integration role: allocates/initializes a `mei_device` via `mei_me_dev_init()`, points backend MMIO at BAR0 + `0x1000`, registers with MEI core, installs ME IRQ handlers, and drives start/stop/restart.
- Runtime PM model: unlike `pci-me.c`, runtime suspend just marks `hw->pg_state = MEI_PG_ON`; runtime resume clears it and directly invokes `mei_me_irq_thread_handler()` to drain deferred work.
- Risks: firmware handshake failure is explicitly tolerated after registration so sysfs FW-status access survives; teardown ordering around IRQ vectors, `mei_deregister()`, and PM state must stay aligned; the resume path assumes threaded IRQ handler is safe to call manually.
- Study notes: compare with `pci-me.c` for a newer/simpler platform backend; CSC uses `guard()`/`scoped_guard()` cleanup helpers and `pci_alloc_irq_vectors()` instead of legacy MSI toggling.

## `sources/bpf-next/drivers/misc/mei/pci-me.c`
- Purpose: main PCI driver for classic Intel Management Engine Interface devices across many chipsets.
- Important symbols: very large `mei_me_pci_tbl[]`, `mei_me_probe()`, `mei_me_shutdown/remove()`, PM-domain helpers `mei_me_set_pm_domain()` / `mei_me_unset_pm_domain()`, runtime PM callbacks using `mei_me_pg_enter_sync()` / `mei_me_pg_exit_sync()`.
- Dependencies: PCI, DMA, IRQ, runtime PM, `mei_dev.h`, ME backend helpers and tracepoints.
- Integration role: maps BAR0, initializes `mei_device` with `mei_me_dev_init()`, registers core device, enables MSI when possible, installs threaded IRQ handler, starts firmware link, and overlays a custom PM domain to keep runtime PM in D0i states instead of PCI D3.
- Important configuration: `mei_me_read_fws()` reads FW status from PCI config space; `mei_me_quirk_probe()` lets per-generation config reject invalid pseudo-MEI devices; probe type is asynchronous.
- Risks: start failure is fatal here, unlike CSC; MSI enable/disable and IRQ request/free are mirrored in system suspend/resume and must remain symmetric; runtime PM error paths schedule `reset_work`, so suspend/resume bugs can cascade into link resets.
- Study notes: this file is the reference transport for how `struct mei_device` is expected to be wired to hardware and PM; pair it with `mei_dev.h` when following core state changes.

## `sources/bpf-next/drivers/misc/mei/pci-txe.c`
- Purpose: PCI MEI transport for Intel TXE devices (Baytrail/Cherrytrail).
- Important symbols: `mei_txe_probe()`, TXE PM-domain hooks, runtime PM using `mei_txe_aliveness_set_sync()`, system sleep suspend/resume IRQ teardown/reinstall.
- Dependencies: MEI core header plus TXE-specific backend `hw-txe.h`; PCI, PM domain, runtime PM, threaded IRQs.
- Integration role: initializes TXE-specific `mei_device`, maps multiple BARs (`SEC_BAR`, `BRIDGE_BAR`), registers with MEI core, clears spurious interrupts, starts link, and overrides runtime PM to use TXE-native low-power states rather than PCI D-states.
- Hardware details: DMA mask prefers 36-bit then 32-bit; MSI is opportunistic; with MSI the quick handler is omitted and only the threaded handler is used.
- Risks: runtime suspend intentionally keeps IRQ enabled because the device remains in D0; PM callbacks schedule `reset_work` on non-`-EAGAIN` failures; teardown must not race with pending work or interrupts.
- Study notes: structurally similar to `pci-me.c`, but the power-management semantics differ materially because TXE uses an “aliveness” handshake instead of ME power gating.

## `sources/bpf-next/drivers/misc/mei/platform-vsc.c`
- Purpose: platform-device MEI transport layered over Intel Visual Sensing Controller transport (`vsc_tp`), effectively adapting VSC messages into the generic MEI hardware-ops model.
- Important symbols: private `struct mei_vsc_hw`, `mei_vsc_hw_ops`, `mei_vsc_event_cb()`, `mei_vsc_probe()/remove()`, MEI buffer limits `MEI_VSC_MAX_MSG_SIZE`.
- Dependencies: `mei_dev.h`, `vsc-tp.h`, platform devices, PM runtime, polling helpers, unaligned access helpers.
- Integration role: allocates a `mei_device` plus inline hardware tail, registers a VSC transport event callback, exposes VSC as a MEI instance with custom read/write/reset/interrupt ops, and lets MEI core reuse its normal IRQ/read/write dispatch paths.
- Protocol details: host startup polls `mei_vsc_read_helper()` until firmware becomes readable; transmit prepends `struct mei_msg_hdr`; receive caches one full VSC packet in `rx_buf` and serves header/body back through `read_hdr`/`read`.
- Risks: `mei_vsc_write()` increments `write_lock_cnt` before transfer and decrements with `atomic_dec_if_positive()`, so balance depends on no underflow bugs; `mei_vsc_read_slots()` strictly requires MEI header length to match VSC payload size; event callback skips processing during reset/init states and schedules core reset on unexpected read errors.
- Study notes: this file is a concrete example of implementing `struct mei_hw_ops` without PCI/MMIO hardware.

## `sources/bpf-next/drivers/misc/mei/pxp/Kconfig`
- Purpose: Kconfig entry for the MEI PXP client driver.
- Important configuration: `CONFIG_INTEL_MEI_PXP` is `tristate`, depends on `INTEL_MEI_ME`, and requires either `DRM_I915`, `DRM_XE`, or `COMPILE_TEST`.
- Integration role: ties MEI PXP support to the graphics stack that consumes it.
- Risks: dependency is compile-time only; runtime component matching in `mei_pxp.c` still decides whether a device pairing is valid.
- Study notes: the help text is i915-centric even though dependency includes `DRM_XE`; the actual code uses i915 component headers.

## `sources/bpf-next/drivers/misc/mei/pxp/Makefile`
- Purpose: build rule for the MEI PXP module.
- Important symbols: `obj-$(CONFIG_INTEL_MEI_PXP) += mei_pxp.o`.
- Integration role: produces a single module/object from `mei_pxp.c` when the Kconfig symbol is enabled.
- Risks: none in logic; it shows there are no extra helper objects in this subdirectory.
- Study notes: build footprint is intentionally minimal.

## `sources/bpf-next/drivers/misc/mei/pxp/mei_pxp.c`
- Purpose: MEI client-bus translation layer for PXP services, exporting `i915_pxp_component_ops` so graphics code can exchange PXP messages with ME firmware.
- Important symbols: retry/reset helper `mei_pxp_reenable()`, transport ops `mei_pxp_send_message()`, `mei_pxp_receive_message()`, GSC path `mei_pxp_gsc_command()`, component master ops, GUID `MEI_GUID_PXP`.
- Dependencies: MEI client bus, Linux component framework, DRM i915 component/PXP TEE interfaces, PCI topology checks.
- Integration role: binds to a PXP MEI client UUID, enables the client, allocates an `i915_pxp_component`, and registers itself as a component master to bind with an Intel display/GPU requester.
- Error handling: send/recv retry by disabling and re-enabling the MEI client on `-ENOMEM`, `-ENODEV`, or `-ETIME`; receive retries once on `-ENOMEM` after `msleep(20)`.
- Risks: resetting the whole MEI client channel as generic recovery may affect outstanding state; topology matching assumes specific PCI parent/grandparent relationships for dgfx vs PCH cases; component state lives in `mei_cldev` drvdata and must be cleaned consistently.
- Study notes: compare its component matching to `mei_lb.c`; both use MEI as a service provider into the DRM component ecosystem, but the PXP path also exposes scatter-gather GSC commands.

## `sources/bpf-next/drivers/misc/mei/pxp/mei_pxp.h`
- Purpose: placeholder header for MEI PXP-specific status codes.
- Important symbols: `enum me_pxp_status` currently only defines `ME_PXP_STATUS_SUCCESS = 0x0000`.
- Integration role: very small shared header for `mei_pxp.c`; in this subset it carries almost no behavior.
- Risks: the enum is incomplete relative to a real protocol space, so code in this subset is not using detailed status decoding.
- Study notes: likely meant to grow with more protocol-visible status values.

## `sources/bpf-next/drivers/misc/mei/vsc-fw-loader.c`
- Purpose: firmware-loader implementation for Intel Visual Sensing Controller transport, handling silicon identification, firmware image discovery, validation, and staged boot/download.
- Important symbols: image magic constants, ROM/FW packet sizes, image-name formats, command enums, wire structs `vsc_rom_cmd`, `vsc_rom_cmd_ack`, `vsc_fw_cmd`, image container structs `vsc_img`, `vsc_fw_sign`, loader state `struct vsc_fw_loader`, exported `vsc_tp_init()`.
- Dependencies: ACPI for sensor naming (`SID` method), firmware loader API, endian helpers, `vsc-tp.h` ROM transfer API.
- Integration role: this is the bootstrap path called by VSC transport init; it discovers sensor-specific ACE/CFG firmware plus shared CSI firmware, splits them into fragments, pushes the bootloader first, then firmware fragments, then boots the camera firmware.
- Validation logic: checks magic numbers, image counts, image sizes, image-location fields, supported stepping versions, and SKU config sizing; computes simple additive CRC with `vsc_sum_crc()`.
- Risks: many bounds checks are present but image walking is pointer-heavy; additive CRC is protocol-defined but weak; several commands reuse fixed-size buffers and assume firmware honors exact package sizes; sensor name length and lowercase normalization directly affect firmware filename resolution.
- Study notes: the fragment map is explicit and worth tracing; CSI provides bootloader + multiple firmware pieces, ACE contributes vision/config fragments, and SKU config is loaded separately at a fixed address.

## `sources/bpf-next/drivers/misc/mei/vsc-tp.c`
- Purpose: SPI-based transport layer for Intel Visual Sensing Controller, including packet framing, CRC, wakeup/reset GPIO choreography, IRQ handling, child platform-device creation, and exported transfer helpers.
- Important symbols: packet constants (`VSC_TP_PACKET_SYNC`, `VSC_TP_MAX_MSG_SIZE`, `VSC_TP_MAX_XFER_COUNT`), `struct vsc_tp_packet_hdr`, private `struct vsc_tp`, exported APIs `vsc_tp_xfer()`, `vsc_tp_rom_xfer()`, `vsc_tp_reset()`, `vsc_tp_need_read()`, callback registration, IRQ enable/disable/synchronize.
- Dependencies: SPI core, ACPI GPIO mappings, IRQ/workqueue primitives, CRC32, `vsc-tp.h`.
- Integration role: low-level transport service for both the firmware loader and the MEI-over-VSC adapter; probe also instantiates a platform child `"intel_vsc"` and passes the `struct vsc_tp *` via platform data.
- Protocol details: normal transfers use little-endian packet headers plus CRC over header+payload; ROM transfers are big-endian raw block exchanges; wakeup uses GPIO handshake and an interrupt-backed wait queue.
- Risks: `vsc_tp_xfer()` writes CRC with `sizeof(pkt)` instead of `sizeof(pkt->hdr)`, which is suspicious because `pkt` is a pointer, not the packet header size; helper state machines around re-syncing on `VSC_TP_PACKET_SYNC` and multi-transfer reassembly are fragile; comment in header says callbacks run in interrupt context, but implementation invokes them from scheduled work.
- Study notes: read this with `platform-vsc.c` and `vsc-fw-loader.c`; it is the transport foundation those layers assume.

## `sources/bpf-next/drivers/misc/mei/vsc-tp.h`
- Purpose: public header for the VSC transport layer API.
- Important symbols: command IDs `VSC_TP_CMD_WRITE/READ/ACK/NACK/BUSY`, opaque `struct vsc_tp`, callback typedef `vsc_tp_event_cb_t`, exported transfer/reset/IRQ functions.
- Dependencies: Linux integer types only.
- Integration role: interface consumed by `platform-vsc.c` and `vsc-fw-loader.c`.
- Risks: header comment says event callback runs in interrupt context and payload validity is transient, but current implementation in `vsc-tp.c` dispatches through workqueue context with no payload argument.
- Study notes: use the C file, not the comment alone, to understand actual callback semantics in this tree snapshot.

## `sources/bpf-next/drivers/misc/mrvl_cn10k_dpi.c`
- Purpose: Marvell Octeon CN10K DPI PF driver exposing device configuration via misc ioctls and servicing PF↔VF mailbox setup for queue initialization.
- Important symbols: extensive MMIO register/bitfield macros, mailbox parsers `DPI_MBOX_*`, data structs `dpipf`, `dpipf_vf`, `dpi_mbox`, ioctl handlers `dpi_mps_mrrs_config()` and `dpi_engine_config()`, probe/remove, IRQ init.
- Dependencies: PCI, miscdevice, SR-IOV helper, MSI-X, UAPI `mrvl_cn10k_dpi.h`.
- Integration role: initializes PF global registers, allocates mailbox state per VF, services mailbox interrupts to configure per-VF queue resources, and exposes PF-side tuning knobs to userspace through `/dev/<KBUILD_MODNAME>`.
- Mailbox flow: IRQ on vector `0x75` schedules per-VF work; work reads VF request registers, validates VF ID, applies queue open/close via `queue_config()`, and writes ACK/NACK.
- Risks: queue open v1/v2 differ in `csize` interpretation; mailbox worker treats `msg.word_l == (u64)-1` as invalid sentinel; many hardware limits are validated but there is little synchronization beyond per-mailbox mutex; probe error path after `misc_register()` failure does not explicitly undo IRQ vector action beyond devm cleanup.
- Study notes: `dpi_init()` defaults engine FIFOs, DMA control, EBUS MRRS/MPS, and FIFO threshold; user ioctls only tune MPS/MRRS and engine buffer/MOLR, not VF queue lifecycle.

## `sources/bpf-next/drivers/misc/nsm.c`
- Purpose: virtio driver for Amazon Nitro Secure Module, exposing raw CBOR message exchange through `/dev/nsm` and RNG bytes through the hwrng subsystem.
- Important symbols: `struct nsm`, request/response buffers in `struct nsm_msg`, CBOR helpers `cbor_object_is_array()` / `cbor_object_get_array()`, virtqueue callback and send/receive path `nsm_sendrecv_msg_locked()`, raw ioctl path, `nsm_rng_read()`.
- Dependencies: virtio, miscdevice, hwrng, UAPI `linux/nsm.h`, CBOR parsing done manually.
- Integration role: a single virtqueue carries both raw user requests and internal `GetRandom` requests; access is serialized by `nsm->lock`.
- Protocol details: raw ioctl passes opaque user payloads; RNG path emits CBOR text `"GetRandom"` and expects a CBOR map containing a `"random"` byte array.
- Risks: manual CBOR parsing is intentionally narrow and trusts only a small subset of encodings; timeout is large (2 minutes) and queue cleanup on errors is coarse; driver exposes `/dev/nsm` with mode `0666`, so policy must come from the environment rather than device permissions.
- Study notes: `misc_init` in `struct nsm` is unused in this subset; the virtqueue uses separate outbuf and inbuf entries and validates returned cookie pointers to ensure completion ordering.

## `sources/bpf-next/drivers/misc/ntsync.c`
- Purpose: misc driver implementing NT-style semaphores, mutexes, and events as kernel-managed objects with wait-any and wait-all semantics, each object surfaced as an anonymous file descriptor.
- Important symbols: `struct ntsync_obj`, `struct ntsync_q`, `struct ntsync_device`; object ops for sem/mutex/event create/read/update; wait engines `ntsync_wait_any()` and `ntsync_wait_all()`; custom locking helpers `obj_lock()`, `ntsync_lock_obj()`, `dev_lock_obj()`.
- Dependencies: anon inodes, miscdevice, uapi `linux/ntsync.h`, hrtimer scheduling, spinlocks/mutexes, file descriptor helpers.
- Integration role: `/dev/ntsync` is a namespace device; ioctls create per-object fds or execute waits across object fds belonging to the same namespace device.
- Concurrency model: single-object ops use `obj->lock` unless the object is implicated in wait-all, in which case `dev->wait_all_lock` serializes multi-object state transitions; `all_hint` is an optimization to avoid taking the global lock on every wake.
- Risks: the wait logic is subtle and correctness depends on ordering between `all_waiters`, `any_waiters`, `dev_locked`, and atomic `q->signaled`; object type-specific wake paths modify state as part of waking; error returns like `-EOWNERDEAD` are overloaded as success-with-condition.
- Study notes: `setup_wait()` optionally appends an alert object after the normal wait set; wait-any preserves required “normal objects before alert object” ordering by queueing/checking alert last.

## `sources/bpf-next/drivers/misc/ocxl/Kconfig`
- Purpose: build-time configuration for OpenCAPI coherent accelerator support.
- Important configuration: `CONFIG_OCXL` is `tristate`, depends on `HOTPLUG_PCI_POWERNV`, selects `OCXL_BASE`, defaults to module; `OCXL_BASE` selects `PPC_COPRO_BASE`.
- Integration role: gates the whole OCXL driver stack on POWER/OpenCAPI-capable systems.
- Risks: architecture dependence is strong; nothing here is portable outside POWERNV.
- Study notes: the help text clearly distinguishes OCXL from IBM CAPI/CXL support.

## `sources/bpf-next/drivers/misc/ocxl/Makefile`
- Purpose: build composition for the OCXL driver stack.
- Important symbols: `ocxl-y` aggregates `main.o pci.o config.o file.o pasid.o mmio.o link.o context.o afu_irq.o sysfs.o trace.o core.o`; `obj-$(CONFIG_OCXL) += ocxl.o`; `CFLAGS_trace.o := -I$(src)`.
- Integration role: shows OCXL is a multi-object monolithic module with internal subcomponents rather than separate modules.
- Risks: tracepoint build path depends on special include flags; `CONFIG_PPC_WERROR` promotes warnings to errors.
- Study notes: this subset only exposes some of the listed source files, so behavior is incomplete without the remaining OCXL sources.

## `sources/bpf-next/drivers/misc/ocxl/afu_irq.c`
- Purpose: AFU interrupt allocation/mapping layer for OCXL contexts.
- Important symbols: private `struct afu_irq`, ID/offset translation helpers, exported `ocxl_afu_irq_alloc()`, `ocxl_afu_irq_free()`, `ocxl_afu_irq_get_addr()`, and `ocxl_irq_set_handler()`.
- Dependencies: IRQ domain/XIVE APIs, POWER OCXL platform helpers (`pnv-ocxl.h`, `xive.h`), `ocxl_internal.h`, tracing.
- Integration role: per-context interrupt IDs are allocated from an `idr`, backed by platform link IRQs, mapped to Linux virqs, exposed to userspace as mmap offsets, and optionally bound to eventfd-backed handlers by `file.c`.
- Risks: `ocxl_afu_irq_free_all()` iterates `idr_for_each_entry()` while freeing entries but does not remove them from the IDR here, so safety depends on `afu_irq_free()` side effects not invalidating iteration unexpectedly; IRQ mmap offsets are page-granular and must match `context.c` logic exactly.
- Study notes: the hardware trigger address comes from XIVE chip data `xd->trig_page`, which is what userspace maps for AFU interrupt signaling.

## `sources/bpf-next/drivers/misc/ocxl/config.c`
- Purpose: PCI/DVSEC configuration reader/writer for OCXL functions and AFUs.
- Important symbols: DVSEC discovery helpers, exported readers `ocxl_config_read_function()` / `ocxl_config_read_afu()`, setters for actag/PASID/TL/AFU state, PASID termination, reset-reload accessor helpers.
- Dependencies: PCI config-space APIs, POWER OCXL platform calls (`pnv_ocxl_*`), `misc/ocxl-config.h`, `ocxl_internal.h`.
- Integration role: decodes OCXL capability layout from PCI DVSEC, validates function/AFU metadata, configures transport-layer template/rate settings, and programs actag/PASID allocations assigned by higher layers.
- Key decoded fields: PASID capability, function max AFU index, AFU template version/name/MMIO/LPC memory, AFU control PASID/actag support, vendor-specific reset-reload state.
- Risks: several config reads poll on “data valid” or “termination in progress” bits with busy loops and timeouts; template parsing depends on version-specific length/layout; actag enable/base setters use narrow writes into config registers and assume masking is sufficient.
- Study notes: this file is the best source for OCXL PCI capability semantics in the subset; follow it before reading `core.c`.

## `sources/bpf-next/drivers/misc/ocxl/context.c`
- Purpose: lifecycle and MMU-facing state for one OCXL AFU context/PASID.
- Important symbols: `ocxl_context_alloc()/free()`, `ocxl_context_attach()/detach()`, mmap fault handlers for per-process MMIO and AFU IRQ trigger pages, XSL fault callback `xsl_fault_error()`.
- Dependencies: scheduler/mm structures, OCXL link APIs, config helpers, tracing, internal context/AFU types.
- Integration role: allocates PASIDs from the AFU, attaches them to platform link process elements, exposes per-context MMIO and interrupt trigger mappings to userspace, and records translation fault events for later delivery through `file.c`.
- Mapping behavior: offsets below `irq_base_offset` map per-process MMIO; offsets above map a single AFU IRQ trigger page; all mappings are noncached `VM_IO | VM_PFNMAP`.
- Risks: detach returning `-EBUSY` after PASID termination timeout intentionally leaks the context to avoid tearing down a still-usable PE; mmap validity depends on current attach state; mapping invalidation on force detach uses `unmap_mapping_range()`.
- Study notes: the status machine here is small (`OPENED`, `ATTACHED`, `CLOSED` implied by code) but critical for ioctl/mmap/release behavior in `file.c`.

## `sources/bpf-next/drivers/misc/ocxl/core.c`
- Purpose: top-level OCXL function and AFU discovery/configuration/orchestration.
- Important symbols: reference helpers `ocxl_afu_get/put()`, function open/close `ocxl_function_open()/close()`, AFU fetch/list accessors, internal allocation/configuration routines for functions and AFUs.
- Dependencies: IDR, PCI, OCXL config/link/pasid/actag subsystems, device model, `ocxl_internal.h`.
- Integration role: initializes one `ocxl_fn` per PCI function, reads function config, allocates global actag/PASID resources, sets up TL/link, discovers AFUs by index, configures each AFU, maps MMIO, and activates AFUs.
- Resource model: function-level actag/PASID capacity is assigned first, then subdivided among AFUs; each AFU keeps its own config, actag slice, PASID slice, MMIO ranges, and list linkage.
- Risks: enabling the PCI device happens before full validation; some failure paths continue after AFU init errors and just skip the broken AFU; MMIO BAR reservation is reference-counted per function and must stay balanced across AFU setup/teardown.
- Study notes: `ocxl_function_open()` is the main enumeration entrypoint; pairing this with `config.c`, `context.c`, and `file.c` gives the full OCXL control flow.

## `sources/bpf-next/drivers/misc/ocxl/file.c`
- Purpose: character-device/userspace interface for OCXL AFUs, including context creation, attach, IRQ allocation/binding, mmap, poll/read event delivery, and device registration under `/dev/ocxl/`.
- Important symbols: minor allocator via `idr`, AFU file ops `ocxl_afu_fops`, ioctl handlers for attach/IRQ/metadata/features/P9 wait, eventfd-backed IRQ callback, event read path for XSL faults, `ocxl_file_register_afu()` / `ocxl_file_unregister_afu()`.
- Dependencies: VFS, cdev/class/device model, eventfd, poll, UAPI `misc/ocxl.h`, PPC-specific register/thread-ID helpers, OCXL context APIs.
- Integration role: each AFU gets a visible character device; opening allocates a fresh `ocxl_context`; ioctls attach the context and manage interrupts; mmap exposes per-process MMIO and IRQ trigger pages; poll/read expose asynchronous fault events.
- Event model: only XSL fault errors are surfaced in this subset, packed as `ocxl_kernel_event_header` plus `ocxl_kernel_event_xsl_fault_error`.
- Risks: ioctl compatibility relies on shared struct layouts; `afu_release()` ignores the return code except for skipping free on `-EBUSY`; the device naming scheme includes AFU name, PCI dev name, and AFU index, so malformed AFU names from config would leak into devnode naming if upstream validation failed.
- Study notes: this file is the user ABI layer for the OCXL subset; read it after `context.c` and `afu_irq.c` to understand how kernel resources surface to applications.
