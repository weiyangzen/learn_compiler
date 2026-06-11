## `sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_hw.c`
Purpose: low-level Octeon endpoint hardware access layer for the Marvell vDPA driver. It handles MMIO mailbox exchanges, virtio PCI capability discovery, feature negotiation, queue programming, and config-space reads.

Important symbols/configuration: `octep_process_mbox()` is the core request/response path for `GET/SET_VQ_STATE`; `OCTEP_HW_TIMEOUT` drives all polling; `feature_sel_write_with_timeout()` and `octep_write_queue_select()` implement device-specific ack semantics on selector registers; `octep_hw_caps_read()` walks vendor/virtio PCI caps and populates `oct_hw`.

Dependencies/integration: depends on `octep_vdpa.h`, virtio PCI common config helpers (`vp_ioread16`, `vp_iowrite64_twopart`), PCI BAR mappings, and firmware-defined signatures/vendor data. `octep_vdpa_main.c` uses this file as its hardware backend.

Risks: mailbox buffer size must be 4-byte aligned; mailbox/capability parsing assumes firmware/MMIO layout correctness; queue-select/feature-select polling is device-specific and can stall startup; `octep_hw_caps_read()` trusts capability chain order/content after minimal validation; `octep_get_config_size()` only knows `NET` and `CRYPTO`.

Study notes: the file models a modern virtio device whose config space is firmware-emulated in BAR memory rather than standard PCI config reads, so capability reads are done via `octep_pci_caps_read()` instead of normal PCI helpers.

## `sources/bpf-next/drivers/vdpa/octeon_ep/octep_vdpa_main.c`
Purpose: top-level Marvell Octeon vDPA PCI driver. It manages PF/VF probing, SR-IOV setup, vDPA management device registration, vDPA device creation, and IRQ routing.

Important symbols/configuration: `octep_vdpa_ops` exposes the vDPA config ops; `octep_vdpa_setup_task()` asynchronously waits for VF BAR readiness, maps caps BAR, reads hardware caps, and registers `vdpa_mgmt_dev`; PF helpers shrink/expand BAR exposure for VF partitioning; `octep_vdpa_intr_handler()` maps shared MSI-X vectors to rings round-robin.

Dependencies/integration: uses `octep_vdpa_hw.c` for all device-specific MMIO operations, Linux PCI/SR-IOV APIs, and core vDPA registration (`vdpa_mgmtdev_register`, `_vdpa_register_device`). The driver presents a management interface on VFs and uses PF-side mailbox BAR signaling to provision them.

Risks: interrupt handler breaks after first matching queue callback on a vector, so simultaneous pending notifications on other mapped queues may wait for another interrupt; setup relies on a workqueue polling a mailbox signature for up to 5 seconds; BAR shrinking/assignment logic is hardware-layout-specific; warning text in `octep_vdpa_dev_add()` mentions `VIRTIO_F_ACCESS_PLATFORM`, but `octep_verify_features()` does not enforce it.

Study notes: this driver is split between PF orchestration and VF vDPA functionality. The PF mostly enables SR-IOV and hands each VF a BAR slice; the VF later self-registers as a vDPA management device.

## `sources/bpf-next/drivers/vdpa/pds/Makefile`
Purpose: Kbuild manifest for the AMD/Pensando PDS vDPA driver.

Important symbols/configuration: `obj-$(CONFIG_PDS_VDPA) := pds_vdpa.o`; the final module is composed from `aux_drv.o`, `cmds.o`, `debugfs.o`, and `vdpa_dev.o`.

Dependencies/integration: built only when `CONFIG_PDS_VDPA` is enabled. The split suggests auxiliary-bus probe/bootstrap, adminq command transport, optional debugfs visibility, and vDPA device logic.

Risks/study notes: no tests or extra build conditionals are visible here; debugfs is compiled in unconditionally as part of the module.

## `sources/bpf-next/drivers/vdpa/pds/aux_drv.c`
Purpose: auxiliary-bus entrypoint for the Pensando/AMD vDPA VF device. It allocates per-VF state, fetches management capabilities, probes virtio-modern BAR layout, registers/unregisters the vDPA management device, and manages debugfs lifecycle.

Important symbols/configuration: `pds_vdpa_probe()` wires up `struct pds_vdpa_aux`; `pds_vdpa_device_id_check()` constrains probing to Pensando vDPA VFs; `vp_modern_probe()` discovers virtio modern config; `pds_vdpa_cleanup()/init()` register the auxiliary driver and debugfs root.

Dependencies/integration: depends on the PDS auxiliary bus/core/adminq headers, `vp_modern_probe()` from virtio PCI modern support, and management info from `pds_vdpa_get_mgmt_info()` in `vdpa_dev.c`.

Risks: cleanup path frees IRQ vectors on `err_free_mgmt_info`, so `pds_vdpa_get_mgmt_info()` must have allocated them or cleanup may be asymmetrical; `remove()` assumes `vdpa_aux->pdsv` may exist and calls `pds_vdpa_release_irqs()` accordingly; only one auxiliary ID is supported.

Study notes: this file is the handoff layer from Pensando’s PF/VF infrastructure into generic virtio-modern and vDPA code. Actual vDPA device creation happens later via the management callbacks.

## `sources/bpf-next/drivers/vdpa/pds/aux_drv.h`
Purpose: shared declarations for the Pensando auxiliary-driver layer.

Important symbols/configuration: `struct pds_vdpa_aux` is the central per-VF object, holding the auxiliary parent, `vdpa_mgmt_dev`, optional live `pds_vdpa_device`, fetched `ident`, VF ID, debugfs dentry, virtio-modern device wrapper, and interrupt count.

Dependencies/integration: included by probe, command, debugfs, and vDPA device code; it bridges Pensando PF/VF metadata with generic vDPA and virtio-modern access.

Risks/study notes: lifetime is important because `pdsv` is optional and created/deleted dynamically through management ops rather than at auxiliary probe time.

## `sources/bpf-next/drivers/vdpa/pds/cmds.c`
Purpose: firmware/adminq command wrappers for Pensando vDPA devices.

Important symbols/configuration: `pds_vdpa_init_hw()`, `pds_vdpa_cmd_reset()`, `pds_vdpa_cmd_set_status()`, `pds_vdpa_cmd_set_mac()`, `pds_vdpa_cmd_set_max_vq_pairs()`, `pds_vdpa_cmd_init_vq()`, and `pds_vdpa_cmd_reset_vq()` each populate a `union pds_core_adminq_cmd` and submit it through `pds_client_adminq_cmd()`.

Dependencies/integration: depends on PDS adminq ABI structs/opcodes from `<linux/pds/...>` and on `struct pds_vdpa_device` queue state from `vdpa_dev.h`. `vdpa_dev.c` uses these wrappers when transitioning status and queue readiness.

Risks: queue length is passed as `ilog2(vq_info->q_len)`, so queue sizes must be valid powers of two; packed-ring state is represented by XOR-ing indexes with `invert_idx`; errors are mostly logged at `dev_dbg`, so failures can be quiet in normal logs.

Study notes: this file is the ABI boundary to device firmware. The `reset_vq` completion returns queue indices, making it the source of truth for migration/state save after firmware-side reset.

## `sources/bpf-next/drivers/vdpa/pds/cmds.h`
Purpose: prototypes for the Pensando adminq command wrapper layer.

Important symbols/configuration: declares the hardware init/reset/status/MAC/max-VQ-pairs/queue-init/queue-reset interfaces used by `vdpa_dev.c`.

Dependencies/integration: included by the vDPA device implementation; no local data structures are defined here.

Risks/study notes: small surface area makes the adminq API easier to trace; all stateful behavior is in `cmds.c` and firmware ABIs.

## `sources/bpf-next/drivers/vdpa/pds/debugfs.c`
Purpose: debugfs instrumentation for Pensando vDPA management and live device state.

Important symbols/configuration: `pds_vdpa_debugfs_create/destroy()` manage the module root; `identity_show()`, `config_show()`, and `vq_show()` dump management info, virtio-net config/status/features, and per-queue runtime data; `print_feature_bits_all()` decodes many virtio feature bits to names.

Dependencies/integration: reads from `pds_vdpa_aux`, `pds_vdpa_device`, and `virtio_pci_modern_device`. `aux_drv.c` adds identity nodes at probe time; `vdpa_dev.c` adds/removes live device config/VQ nodes when a vDPA device is created/deleted.

Risks: debugfs output is read-only but exposes detailed queue addresses and MAC/config state; feature decoding is hand-maintained and incomplete for unknown bits; `PRINT_SBIT_NAME` strips the `VIRTIO_CONFIG_S_` prefix by pointer arithmetic, which is terse but brittle to naming changes.

Study notes: useful for tracing feature negotiation and queue programming without instrumenting the adminq path.

## `sources/bpf-next/drivers/vdpa/pds/debugfs.h`
Purpose: declarations for Pensando debugfs helpers.

Important symbols/configuration: exposes root lifecycle, management identity node setup, live device node setup/removal, and reset helper APIs.

Dependencies/integration: shared by `aux_drv.c` and `vdpa_dev.c`.

Risks/study notes: no conditional compilation here, so availability depends on debugfs core behavior rather than local stubs.

## `sources/bpf-next/drivers/vdpa/pds/vdpa_dev.c`
Purpose: main Pensando vDPA device implementation. It defines vDPA config ops, device-add/device-del management callbacks, queue state handling, IRQ management, event-notifier hookup, and management capability discovery.

Important symbols/configuration: `pds_vdpa_ops` is the vDPA ops table; `pds_vdpa_set_status()` orchestrates IRQ allocation, firmware status updates, queue notify mapping, MAC restore, and IRQ teardown; `pds_vdpa_set_vq_ready()` translates queue readiness into adminq init/reset commands; `pds_vdpa_get_mgmt_info()` fetches `ident` via PF adminq DMA and populates `vdpa_mgmt_dev`.

Dependencies/integration: depends on adminq wrapper functions from `cmds.c`, virtio-modern access (`vp_modern_*`), PDS event notification (`pdsc_register_notify`), auxiliary-layer state, and core vDPA management APIs.

Risks: only one live vDPA device per VF is supported; `set_vq_state/get_vq_state` reject access while queues are enabled; used index is forced equal to avail index for interoperability, which may simplify migration semantics but hides partial progress; it advertises `VIRTIO_NET_F_MAC` even when hardware lacks it, then strips it before programming hardware in `set_driver_features()`; IRQ allocation requests one vector per queue, so device limits directly constrain max queues.

Study notes: the code distinguishes `supported_features` from `negotiated_features`, and also between firmware capability (`ident.hw_features`) and management policy (features user may provision via netlink). That separation matters when tracing user-configured device features.

## `sources/bpf-next/drivers/vdpa/pds/vdpa_dev.h`
Purpose: shared runtime structures for the Pensando vDPA device.

Important symbols/configuration: `struct pds_vdpa_vq_info` stores queue readiness, guest addresses, queue length, IRQ identity, notify mapping, doorbell/state indexes, callback, and owning device; `struct pds_vdpa_device` embeds `vdpa_device`, fixed-size `vqs[]`, feature state, queue count, MAC, config callback, and notifier block; constants include `PDS_VDPA_MAX_QUEUES`, `PDS_VDPA_MAX_QLEN`, and `PDS_VDPA_PACKED_INVERT_IDX`.

Dependencies/integration: used across adminq, debugfs, and vDPA ops.

Risks/study notes: queue array is statically sized at 65, so management info clamps `max_supported_vqs` to stay within that limit.

## `sources/bpf-next/drivers/vdpa/solidrun/Makefile`
Purpose: Kbuild manifest for the SolidRun vDPA driver.

Important symbols/configuration: `obj-$(CONFIG_SNET_VDPA) += snet_vdpa.o`; linked objects are `snet_main.o`, `snet_ctrl.o`, and conditionally `snet_hwmon.o` under `CONFIG_HWMON`.

Dependencies/integration: the driver is split into main PCI/vDPA logic, control-plane transport, and optional hwmon support.

Risks/study notes: hwmon support is optional at build time and also checked at runtime in the driver.

## `sources/bpf-next/drivers/vdpa/solidrun/snet_ctrl.c`
Purpose: SolidRun control-plane transport between host driver and DPU firmware. It implements control-message send/ack and chunked data reads, including queue state retrieval and suspend/resume/destroy commands.

Important symbols/configuration: control opcodes include `DESTROY`, `READ_VQ_STATE`, `SUSPEND`, `RESUME`; `snet_ctrl_read_from_dpu()` is the chunked read protocol for config version 2+; `snet_send_ctrl_msg_old()` supports config version 1’s opcode-only mechanism; `ctrl_lock` plus `ctrl_spinlock` serialize the two-register command launch.

Dependencies/integration: depends on `struct snet`, BAR offsets from `snet_vdpa.h`, and DPU control register layout. `snet_main.c` uses these helpers for reset, suspend/resume, and VQ state readout.

Risks: config-version split means older devices cannot support arbitrary VQ state set; chunked reads rely on firmware clearing/set bits correctly; synchronization is subtle because the driver must update both ctrl and opcode registers atomically enough for firmware expectations.

Study notes: the protocol is state-machine based: wait for empty, program request, stream chunks until `in_process` clears, then wait for opcode register to clear as final completion.

## `sources/bpf-next/drivers/vdpa/solidrun/snet_hwmon.c`
Purpose: exposes DPU monitor readings via the Linux hwmon subsystem.

Important symbols/configuration: fixed register offsets under `psnet->cfg.hwmon_off` cover temperatures, current, power, and voltage; `snet_howmon_read()` dispatches reads by sensor type/attribute/channel; `snet_hwmon_info` defines exposed channels/labels; `psnet_create_hwmon()` registers the hwmon device.

Dependencies/integration: depends on `psnet_read64()` and `struct psnet` from `snet_vdpa.h`. Called from PF probe when `SNET_CFG_FLAG_HWMON` is advertised and `CONFIG_HWMON` is enabled.

Risks: all attributes are reported read-only; naming has minor typos (`howmon`, `hwmono`) but functionally local; no unit conversion logic is visible, so consumers must trust firmware units.

Study notes: this is PF-only observability and not part of vDPA device semantics.

## `sources/bpf-next/drivers/vdpa/solidrun/snet_main.c`
Purpose: main SolidRun PCI/vDPA driver covering PF config discovery, VF instantiation, virtqueue/IRQ setup, feature negotiation, config writeback to the DPU, and device lifecycle.

Important symbols/configuration: `snet_config_ops` is the vDPA ops table; `psnet_read_cfg()` parses the PF-published BAR config and discovers per-VF device definitions; `snet_write_conf()` serializes negotiated runtime state into the DPU’s host config area and waits for signature clear as ACK; PF and VF have separate probe/remove paths.

Dependencies/integration: uses helpers from `snet_ctrl.c`, shared structs/macros from `snet_vdpa.h`, PCI SR-IOV/MSI-X APIs, and optionally hwmon creation. PF owns global config and possibly IRQ vectors; VF becomes the registered vDPA device.

Risks: the host-written config ABI is manual and packed by offsets, so host/DPU layout mismatches are critical; `snet_write_conf()` writes `*(u32 *)&vq_state` for config v2+, so only the first 32 bits of `struct vdpa_vq_state` are serialized here; PF IRQ-index allocation is global and order-sensitive via `next_irq`; BAR detection polls for a magic signature and can fail if firmware is late or misconfigured.

Study notes: unlike the Marvell/PDS drivers, this one reads a firmware-described device catalog from the PF BAR and then matches VFs by `vfid`, making PF config parsing the key starting point.

## `sources/bpf-next/drivers/vdpa/solidrun/snet_vdpa.h`
Purpose: common data structures and MMIO helpers for the SolidRun vDPA driver.

Important symbols/configuration: `struct snet_vq`, `struct snet`, `struct snet_dev_cfg`, `struct snet_cfg`, and `struct psnet` define per-queue, per-VF, per-device-config, PF-global-config, and PF runtime state; `SNET_CFG_VER()` gates ABI features by negotiated config version; helpers implement 32/64-bit BAR reads/writes with low-half-first ordering.

Dependencies/integration: shared by `snet_main.c`, `snet_ctrl.c`, and `snet_hwmon.c`.

Risks/study notes: `__packed` is used on config structs because they mirror BAR ABI; low-half-first 64-bit access ordering is explicitly part of the firmware contract.

## `sources/bpf-next/drivers/vdpa/vdpa.c`
Purpose: core vDPA bus implementation plus generic netlink management/control plane. It provides device allocation/registration, management-device registration, bus probe/remove hooks, locking, and userspace-visible netlink commands for listing, creating, deleting, querying, and configuring vDPA devices.

Important symbols/configuration: global `vdpa_dev_lock` serializes management/device operations; `__vdpa_alloc_device()` initializes `struct vdpa_device`; `_vdpa_register_device()` and `_vdpa_unregister_device()` are lock-held variants used by management callbacks; `vdpa_mgmtdev_register()` populates the management-device list; netlink handlers implement `MGMTDEV_GET`, `DEV_NEW`, `DEV_DEL`, `DEV_GET`, `DEV_CONFIG_GET`, `DEV_VSTATS_GET`, and `DEV_ATTR_SET`.

Dependencies/integration: all vendor drivers in this subset register `vdpa_mgmt_dev` and/or `vdpa_device` through this core. It depends on generic netlink, virtio device IDs/config structs, and the per-device `vdpa_config_ops`.

Risks: create/delete flows assume drivers obey locking contract when using `_vdpa_*` helpers; feature/config access may trigger implicit feature setup (`vdpa_get_config_unlocked()` calls `vdpa_set_features_unlocked(vdev, 0)` if needed); netlink feature validation is partly class-specific and can reject ambiguous multi-class management devices; `vdpa_mgmtdev_unregister()` deletes all child devices while holding the global write lock.

Study notes: this file is the control-plane backbone. Vendor drivers mostly plug into `vdpa_mgmt_dev` and `vdpa_config_ops`; the bus and netlink policy live here.

## `sources/bpf-next/drivers/vdpa/vdpa_sim/Makefile`
Purpose: Kbuild manifest for the in-kernel vDPA simulator family.

Important symbols/configuration: `vdpa_sim.o` is the core; `vdpa_sim_net.o` and `vdpa_sim_blk.o` build conditionally under `CONFIG_VDPA_SIM_NET` and `CONFIG_VDPA_SIM_BLOCK`.

Dependencies/integration: core simulator logic is shared by device-class-specific management drivers.

Risks/study notes: no extra glue objects are present; device-class modules depend directly on the core.

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.c`
Purpose: reusable vDPA simulator core implementing generic queue state, IOTLB handling, DMA map/set_map paths, worker execution, config storage, and common vDPA config ops for simulated devices.

Important symbols/configuration: module params `batch_mapping`, `max_iotlb_entries`, and `use_va` switch between `dma_map` vs `set_map` style backends and VA binding; `vdpasim_create()` allocates the simulated device and backing IOTLBs; `vdpasim_work_fn()` runs device-class-specific `work_fn`; `vdpasim_do_reset()` resets queues/IOTLBs/status/generation.

Dependencies/integration: used by `vdpa_sim_blk.c` and `vdpa_sim_net.c`, with per-device behavior injected through `struct vdpasim_dev_attr`. It relies heavily on `vringh`, `vhost_iotlb`, and core vDPA APIs.

Risks: `use_va` requires working MM binding and only makes sense with on-chip-IOMMU-style semantics; there are two config-op tables (`vdpasim_config_ops` vs `vdpasim_batch_config_ops`) with materially different mapping interfaces; queue state handling only stores split-ring `avail_index`; pending kicks are deferred until `resume()` if `DRIVER_OK` is set but `running` is false.

Study notes: the simulator can emulate both map-by-range (`set_map`) and incremental DMA map/unmap backends, which makes it a good reference for vDPA core expectations around address-space management.

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim.h`
Purpose: public/private header for the simulator core and device-class frontends.

Important symbols/configuration: `VDPASIM_FEATURES` is the baseline transport feature set; `struct vdpasim_virtqueue`, `struct vdpasim_dev_attr`, and `struct vdpasim` define queue state, per-device-class callbacks/capabilities, and simulator runtime state; helper functions convert virtio-endian values based on negotiated `VIRTIO_F_VERSION_1`.

Dependencies/integration: included by the simulator core and both net/block frontends.

Risks/study notes: endian helpers assume either legacy little-endian or modern mode; cross-endian support is explicitly marked TODO.

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_blk.c`
Purpose: block-device frontend for the simulator. It registers a vDPA management device for `VIRTIO_ID_BLOCK`, creates simulated block devices, and implements request execution against an in-memory backend.

Important symbols/configuration: `VDPASIM_BLK_FEATURES` advertises flush/size/seg/topology/MQ/discard/write-zeroes; `vdpasim_blk_handle_req()` parses virtio-blk requests via `vringh`; `shared_backend` module param optionally shares one storage buffer across devices; `vdpasim_blk_get_config()` populates `virtio_blk_config`.

Dependencies/integration: builds on `vdpasim_create()` from the core and registers via `_vdpa_register_device()`. The live request path uses `vringh_*_iotlb()` helpers and virtio-blk UAPI structs.

Risks: `vdpasim_blk_check_range()` logs when `start_sector > capacity` but only returns false on later checks; backend is volatile RAM only; request handling is synchronous in the worker and bounded to reschedule after a few requests; shared backend is globally serialized with `shared_buffer_mutex`.

Study notes: the request engine is a useful worked example of how a software vDPA backend consumes descriptors and completes used entries via `vringh_complete_iotlb()`.

## `sources/bpf-next/drivers/vdpa/vdpa_sim/vdpa_sim_net.c`
Purpose: network-device frontend for the simulator. It registers a `VIRTIO_ID_NET` management device, simulates TX/RX/control virtqueues, maintains simple packet/cvq stats, and supports management-time MAC/MTU configuration.

Important symbols/configuration: `VDPASIM_NET_FEATURES` includes MAC, STATUS, MTU, CTRL_VQ, and CTRL_MAC_ADDR; `vdpasim_net_work()` loops TX->RX through an in-memory packet buffer; `receive_filter()` only accepts broadcast/multicast or destination MAC match; `vdpasim_net_get_stats()` exports vendor VQ stats through netlink; `vdpasim_net_set_attr()` supports live MAC updates via management ops.

Dependencies/integration: extends the core simulator, uses `vringh` and virtio-net UAPI structures, and plugs into `vdpa.c` vendor stats/attr netlink paths through config ops and `dev_set_attr`.

Risks: packet path is intentionally minimal and not a real network backend; control-queue parsing is limited to MAC address set; stats emission appends multiple name/value pairs into one netlink message and is size-sensitive; `receive_filter()` uses `strncmp()` on MAC bytes, which works bytewise but is semantically string-named.

Study notes: this file shows how a management device can implement `dev_set_attr` for live configuration and `get_vendor_vq_stats` for queue-specific telemetry.

## `sources/bpf-next/drivers/vdpa/vdpa_user/Makefile`
Purpose: Kbuild manifest for the vDPA userspace device (`vduse`) support in this subset.

Important symbols/configuration: module object `vduse.o` is composed from `vduse_dev.o` and `iova_domain.o`; gated by `CONFIG_VDPA_USER`.

Dependencies/integration: this subset only includes the IOVA-domain side, not `vduse_dev.o`.

Risks/study notes: only partial module sources are visible here, so integration details beyond IOVA-domain support are outside the prompt.

## `sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.c`
Purpose: MMU-based software IOTLB and bounce-buffer domain for VDUSE. It manages IOVA allocation, bounce mapping, coherent mappings, mmap exposure of bounce/coherent pages, and synchronization between user/kernel pages and original physical pages.

Important symbols/configuration: `vduse_domain_create()` builds the domain, anon-inode file, two `iova_domain`s, and bounce-map array; `vduse_domain_map_page()/unmap_page()` allocate streaming IOVAs backed by bounce pages; `vduse_domain_alloc_coherent()/free_coherent()` map consistent allocations directly into the IOTLB; `vduse_domain_add_user_bounce_pages()/remove_user_bounce_pages()` swap kernel bounce storage with user-supplied pages; `vduse_domain_mmap_fault()` serves pages to userspace.

Dependencies/integration: relies on `vhost_iotlb`, Linux IOVA allocator, page-copy helpers, anon inodes, and `struct vdpa_map_file` opaque payloads for file-backed mappings. This is the software-IOMMU foundation for VDUSE DMA handling.

Risks: locking is nontrivial (`iotlb_lock`, `bounce_lock`, IOVA allocators); bounce-page sharing across sub-page mappings uses `cmpxchg` and per-segment `orig_phys`, so correctness depends on segment accounting; coherent-page mmap faults assume the backing IOTLB entry still exists; partial user bounce-page mapping is rejected; `vduse_domain_reset_bounce_map()` removes only the special bounce-map IOTLB range.

Study notes: the design splits streaming DMA through a low IOVA bounce region and coherent allocations through a separate direct-mapped IOVA space. The mmap file lets userspace access either bounce or coherent memory by faulting pages from the domain.

## `sources/bpf-next/drivers/vdpa/vdpa_user/iova_domain.h`
Purpose: declarations and constants for the VDUSE IOVA/bounce domain.

Important symbols/configuration: `BOUNCE_MAP_SHIFT/SIZE/MASK/ALIGN` define the sub-page bounce granularity; `struct vduse_bounce_map` stores kernel/user bounce page pointers plus original physical address; `struct vduse_iova_domain` aggregates both IOVA allocators, IOTLB, bounce state, locks, file, and user-bounce mode flag.

Dependencies/integration: consumed by `iova_domain.c` and likely by the unseen `vduse_dev.o`.

Risks/study notes: the header makes clear the domain tracks two separate IOVA spaces (`stream_iovad` and `consistent_iovad`) and exposes bounce-page management as a first-class API, which is central to understanding the implementation.
