## `sources/bpf-next/drivers/extcon/extcon.c`
- Purpose: implements the extcon core framework for external connector devices, exposing cable state via sysfs, notifier chains, property APIs, device registration, and DT lookup helpers.
- Important symbols: `extcon_info[]` maps extcon IDs to type/name metadata; `struct extcon_cable` stores per-cable sysfs attributes plus per-type property arrays/bitmaps; `extcon_sync()`, `extcon_set_state[_sync]()`, `extcon_get/set_property[_sync]()`, `extcon_[un]register_notifier[_all]()` are the main exported APIs.
- State model: `edev->state` is a bitmask indexed by `supported_cable[]` position, not by extcon ID. `find_cable_index_by_id()` is therefore on the hot path for most APIs. `check_mutually_exclusive()` enforces mask groups declared by the provider.
- Dependencies: Linux device/sysfs core, notifier chains, `ida` for IDs, `of` helpers under `CONFIG_OF`, and internal struct layout from `extcon.h` plus public enums/ranges from `<linux/extcon-provider.h>`.
- Integration role: provider drivers allocate/register `struct extcon_dev`, populate supported cables and optional exclusivity masks, then update attachment state/properties; consumers subscribe via notifiers or resolve devices by name / OF phandle.
- Risks: many APIs assume `id` is valid into `extcon_info[]`; bad IDs from callers could index metadata unsafely if not validated elsewhere. Property capability setup is not locked in `extcon_set_property_capability()`. `extcon_sync()` allocates a page under spinlock with `GFP_ATOMIC`, then falls back to a bare `KOBJ_CHANGE` on OOM, so userspace may miss `NAME`/`STATE` env details.
- Study notes: registration builds dynamic per-cable sysfs groups (`cable.N/name`, `cable.N/state`) and optional `mutually_exclusive` directory; detach resets property storage with `init_property()`. `edev->name` is taken from `dev_name(edev->dev.parent)` during registration, overriding any prefilled name.

## `sources/bpf-next/drivers/extcon/extcon.h`
- Purpose: internal extcon header defining `struct extcon_dev`, the framework-owned fields providers must not initialize, and the sysfs/notifier state carried by a registered extcon device.
- Important symbols: `supported_cable` is terminated by `EXTCON_NONE`; `mutually_exclusive` is terminated by `0`; `nh_all` and `nh` are notifier heads; `state` is the attachment bitmap; `extcon_dev_type`, `cables`, and `attr_g_muex` back the generated sysfs layout.
- Dependencies: includes `<linux/extcon-provider.h>` for public extcon IDs, property enums, and provider-facing declarations; relies on forward declaration of `struct extcon_cable` implemented privately in `extcon.c`.
- Integration role: acts as the contract between public provider code and the core implementation in `extcon.c`; comments are operationally important because several fields are overwritten during `extcon_dev_register()`.
- Risks: comment says `name` falls back to parent name if `NULL`, but current implementation in `extcon.c` unconditionally assigns parent name at registration, so custom names are effectively ignored in the visible code.
- Study notes: lock comment says it serializes registration and protects state, but actual global registration serialization is mostly via `extcon_dev_list_lock`; per-device `spinlock_t lock` is primarily for state/property/notifier access and IRQ-safe callers.

## `sources/bpf-next/drivers/firewire/Kconfig`
- Purpose: build-time configuration menu for the FireWire stack, controller/storage/network/sniffer drivers, and several KUnit test targets.
- Important symbols/configuration: `CONFIG_FIREWIRE` is the root tristate and selects `CRC_ITU_T`; functional modules include `FIREWIRE_OHCI`, `FIREWIRE_SBP2`, `FIREWIRE_NET`, `FIREWIRE_NOSY`; test toggles include `FIREWIRE_KUNIT_UAPI_TEST`, `...DEVICE_ATTRIBUTE_TEST`, `...PACKET_SERDES_TEST`, `...SELF_ID_SEQUENCE_HELPER_TEST`, `...OHCI_SERDES_TEST`.
- Dependencies: top-level menu depends on `PCI || COMPILE_TEST`; specific drivers further depend on `FIREWIRE`, `PCI`, `SCSI`, `INET`, or `KUNIT`.
- Integration role: determines which object files from `drivers/firewire/Makefile` are linked and whether test code such as `device-attribute-test.c` is compiled into the core sources.
- Risks: the KUnit configs default on when `KUNIT_ALL_TESTS` is enabled, so test code can be built indirectly; `FIREWIRE` help text points to migration docs but no code-level compatibility layer exists here.
- Study notes: only `FIREWIRE_NOSY` does not depend on the main `FIREWIRE` stack; it is a separate older-hardware sniffer path.

## `sources/bpf-next/drivers/firewire/Makefile`
- Purpose: maps Kconfig selections to FireWire core and feature object composition.
- Important symbols/configuration: `firewire-core-y` aggregates `core-trace.o`, `core-card.o`, `core-cdev.o`, `core-device.o`, `core-iso.o`, `core-topology.o`, `core-transaction.o`; controller/protocol modules are single-object aggregations (`ohci.o`, `sbp2.o`, `net.o`).
- Dependencies: directly tied to `CONFIG_FIREWIRE*` symbols from `Kconfig`, including KUnit test object emission.
- Integration role: shows the real internal layering: tracing is part of core, and `device-attribute-test.c` is not listed because it is textually included by `core-device.c`.
- Risks: ordering inside `firewire-core-y` matters for whole-object linkage visibility only minimally, but inclusion of `core-trace.o` confirms tracepoint definitions live in the core module rather than controller code.
- Study notes: `CONFIG_PROVIDE_OHCI1394_DMA_INIT` adds `init_ohci1394_dma.o`, indicating optional compatibility/bootstrap support outside the main `FIREWIRE_OHCI` switch.

## `sources/bpf-next/drivers/firewire/core-card.c`
- Purpose: card-level core logic: config ROM generation/update, card lifecycle, bus reset scheduling, bus manager contention, broadcast channel allocation, and dummy-driver fallback during removal.
- Important symbols: `fw_compute_block_crc()`, `fw_core_add/remove_descriptor()`, `fw_schedule_bus_reset()`, `fw_schedule_bm_work()`, `fw_card_initialize()`, `fw_card_add()`, `fw_core_remove_card()`, `fw_card_read_cycle_time()`. Internal globals `card_list`, `descriptor_list`, and `tmp_config_rom` drive shared config ROM synthesis.
- Dependencies: uses `struct fw_card_driver` callbacks from `core.h`, shared `fw_workqueue`, transaction helpers like `fw_run_transaction()`, node/device helpers, and tracepoints from `trace/events/firewire.h`.
- Integration role: this is the central bridge between controller-specific drivers and the generic FireWire stack. OHCI-like drivers provide hardware ops; this file sequences them with topology, transaction, and device management policies.
- Bus management details: `bm_work()` decides whether the local node should become bus manager/root, updates gap count via PHY config packets, and allocates broadcast channel 31 when acting as IRM.
- Risks: global `tmp_config_rom` is reused under `card_mutex`; callers must respect that serialization. `fw_card_read_cycle_time()` explicitly documents only best-effort `-ENODEV` detection because the driver pointer can change to the dummy driver after the initial check. Bus-manager logic has many race-sensitive state transitions around `generation`, `reset_jiffies`, and quirk detection.
- Study notes: config ROM generation increments the generation nibble modulo 14 plus 2; descriptor admission validates internal block lengths before inclusion. Removal swaps in a stack-local dummy driver template to avoid use-after-unload of controller callbacks.

## `sources/bpf-next/drivers/firewire/core-cdev.c`
- Purpose: implements the FireWire userspace character-device ABI for raw request/response IO, address handlers, config ROM descriptor injection, isochronous contexts/resources, PHY packet access, mmap’d DMA buffers, and event delivery.
- Important symbols: `struct client` models an open fd; resources are tracked in `resource_xa`; events are queued in `event_list`; `dispatch_ioctl()` routes to `ioctl_handlers[]`; ABI version constants gate event structure evolution (`FW_CDEV_KERNEL_VERSION`, `...EVENT_REQUEST2`, `...EVENT_ASYNC_TSTAMP`, etc.).
- Dependencies: relies heavily on core services from `core.h`/`core-transaction.c`/`core-iso.c`/`core-device.c`, userspace UAPI structs from `<linux/firewire-cdev.h>`, kernel xarray/workqueue/waitqueue/DMA/vm APIs, and global `fw_workqueue`.
- Integration role: this is the primary userspace control plane for the FireWire stack. It turns kernel transactions, bus resets, inbound requests, isochronous completions, and PHY traffic into queued read() events while ioctl/mmap() create and manage the underlying kernel resources.
- Resource model: every allocatable kernel-side object gets a `client_resource` with a release callback and handle stored in `resource_xa`. Shutdown freezes the xarray via `client->in_shutdown`, waits for outbound transactions to flush, then releases remaining resources.
- Risks: lifetime/concurrency is intricate. `queue_event()` drops events after shutdown, so userspace can miss late completions by design. Several paths depend on correct `client_put()` balancing when xarray entries are added/removed. `ioctl_get_cycle_timer()` ignores the return value from `ioctl_get_cycle_timer2()` and copies fields anyway, so error propagation is weak in the visible code.
- ABI notes: older userspace versions get legacy event layouts; request/response timestamp support is conditional on `client->version`. `u64_to_uptr()`/`uptr_to_u64()` preserve compat ioctl pointer semantics.
- Study notes: local-node-only operations are enforced for descriptor and PHY packet ioctls. Iso DMA mapping is lazily done either at `mmap()` time or context-creation time depending on call order.

## `sources/bpf-next/drivers/firewire/core-device.c`
- Purpose: handles device discovery/probing from config ROMs, sysfs attribute generation, unit-device enumeration, device lifecycle across bus resets, and FireWire bus matching/modalias logic.
- Important symbols: CSR parsing helpers `fw_csr_iterator_*()`, `fw_csr_string()`, `search_directory()/search_leaf()`, `get_modalias_ids()`, `fw_bus_type`, `fw_device_rwsem`, `fw_device_xa`, `fw_workqueue`, and work handlers `fw_device_init/refresh/update/shutdown()`.
- Dependencies: consumes topology/node events from `core-topology.c`, transactions for ROM reads and CSR writes, cdev update hooks, and bus/unit driver metadata from `<linux/mod_devicetable.h>`.
- Integration role: translates topology-level nodes into Linux devices: one `fw_device` per node and child `fw_unit` devices for unit directories in the configuration ROM. It also supplies sysfs attributes and modalias strings used for module autoloading.
- Sysfs/config ROM handling: `init_fw_attribute_group()` dynamically includes only attributes whose `show()` succeeds against the current ROM shape, allowing per-device attribute variation. Legacy AV/C vendor-directory layouts are handled explicitly in both attribute resolution and modalias ID extraction.
- Risks: config ROM parsing is retry-heavy and tolerant of malformed firmware, but complexity is high. `read_config_rom()` uses a DFS-like stack over ROM offsets and silently overwrites unsupported/out-of-range entries with zeroed fake immediates. Concurrency around `config_rom`, `config_rom_length`, and `unit->directory` depends on `fw_device_rwsem`.
- Quirk handling: detects IRM 1394-1995-only and Canon bus-manager quirks from the bus info block, plus device-specific root-directory signatures for invalid pending-code ACKs and unstable S400 operation.
- Study notes: rediscovery logic can revive a previously `FW_DEVICE_GONE` device if bus info and root header match; it swaps node associations instead of creating a fresh device, then schedules an update.

## `sources/bpf-next/drivers/firewire/core-iso.c`
- Purpose: provides generic isochronous buffer/context helpers plus client-side IRM channel/bandwidth management.
- Important symbols: buffer APIs `fw_iso_buffer_alloc()`, `fw_iso_buffer_map_dma()`, `fw_iso_buffer_init()`, `fw_iso_buffer_destroy()`, `fw_iso_buffer_lookup()`; context APIs `__fw_iso_context_create()`, `fw_iso_context_destroy/start/queue/queue_flush/flush_completions/stop()`; resource allocator `fw_iso_resource_manage()`.
- Dependencies: controller-specific DMA/context operations come from `struct fw_card_driver`; channel/bandwidth management uses `fw_run_transaction()` against CSR registers on the IRM.
- Integration role: underpins both kernel-internal protocols and the cdev isochronous ABI. It abstracts controller-specific DMA engines while keeping common lifetime, tracepoint, and IRM allocation logic in one place.
- Risks: buffer pages are noncontiguous and DMA-mapped per page; callers must use `fw_iso_buffer_lookup()` rather than assume linear DMA addresses. `fw_iso_buffer_lookup()` returns `0` when not found, which collides with a valid “first byte” style offset convention if a completion ever lands exactly at page base; current check requires `offset > 0`.
- Concurrency/lifecycle: `fw_iso_context_flush_completions()` and `fw_iso_context_stop()` explicitly guard against deadlocking by being called from the context’s own work item. Both may sleep.
- Study notes: allocation prefers `GFP_DMA32`; comments explain why workqueues for isoc paths are configured high-priority and freezable elsewhere. Channel masks use logical channel numbering, while lower-level CSR representation is endian/reversed-bit aware inside `manage_channel()`.

## `sources/bpf-next/drivers/firewire/core-topology.c`
- Purpose: parses self-ID packets after bus reset, builds/updates the in-memory bus topology tree, computes hop/gap metadata, and emits node lifecycle events.
- Important symbols: `fw_node_create()`, `build_tree()`, `update_tree()`, `fw_destroy_nodes()`, `fw_core_handle_bus_reset()`, plus helpers `update_hop_count()` and `update_topology_map()`.
- Dependencies: self-ID decoding helpers from `phy-packet-definitions.h`, node/device event handling through `fw_node_event()`, card state from `core.h`, and tracepoints.
- Integration role: this is the topology engine between low-level bus-reset notifications from controller drivers and higher-level device/card policy. It updates `card->root_node`, `irm_node`, `local_node`, gap count status, and the exposed topology map CSR image.
- Algorithm notes: `build_tree()` consumes self-ID sequences bottom-up using a stack of child subtrees, abuses `node->color` temporarily to remember the parent-port index, then fixes backlinks when the parent node is processed. `update_tree()` compares old and new trees port-by-port to emit found/lost/updated/link/reset events incrementally.
- Risks: correctness is tightly coupled to self-ID parsing assumptions. Invalid parent counts, stack underflow, or mismatched PHY IDs abort topology construction. On failure, code logs and leaves a FIXME for forced bus reset recovery.
- Study notes: `gap_count` becomes `GAP_COUNT_MISMATCHED` if nodes disagree, intentionally forcing later bus-manager reconfiguration. `beta_repeaters_present` is derived from `SCODE_BETA` nodes with more than one connected port and feeds gap-count policy in `core-card.c`.

## `sources/bpf-next/drivers/firewire/core-trace.c`
- Purpose: owns FireWire tracepoint definitions and exports selected completion tracepoints for GPL consumers when tracepoints are enabled.
- Important symbols: `CREATE_TRACE_POINTS` before including `<trace/events/firewire.h>`; conditional `EXPORT_TRACEPOINT_SYMBOL_GPL()` for `isoc_inbound_single_completions`, `isoc_inbound_multiple_completions`, and `isoc_outbound_completions`.
- Dependencies: shared packet/PHY header definition headers and the generated trace event header.
- Integration role: centralizes tracepoint instantiation so all other core files can include the event declarations without multiple-definition issues.
- Risks: tiny file, but build correctness depends on exactly one translation unit defining `CREATE_TRACE_POINTS`.
- Study notes: tracepoint export is conditional on `TRACEPOINTS_ENABLED`, so consumers must tolerate builds without exported symbols.

## `sources/bpf-next/drivers/firewire/core-transaction.c`
- Purpose: implements asynchronous FireWire transaction submission/completion, split-timeout handling, response generation, address-handler dispatch, CSR/topology-map handling, and core module init/cleanup.
- Important symbols: transaction APIs `__fw_send_request()`, `fw_run_transaction()`, `fw_cancel_transaction()`, `fw_cancel_pending_transactions()`, `fw_send_response()`, `fw_get_response_length()`, `fw_request_get_timestamp()`; address APIs `fw_core_add/remove_address_handler()`; request/response handlers `fw_core_handle_request()/response()`.
- Dependencies: uses `struct fw_card_driver` send/cancel/read/write hooks, global `fw_workqueue`, `fw_device_ops`, xarray from `core-device.c`, PHY/async header helpers, and tracepoints.
- Integration role: this is the protocol core for asynchronous request/response handling. It also registers built-in address spaces for topology map, standard CSR registers, and low-memory fallback, and injects default vendor/model descriptors into the config ROM at module init.
- Transaction model: outgoing requests allocate a transaction label, queue a `fw_transaction`, and rely on transport callbacks plus optional split-timeout timers for completion. Incoming requests are materialized as `struct fw_request` with preserved header/data and a precomputed response timestamp.
- Address handling: exclusive address handlers are range-allocated with overlap checks except for FCP, where multiple listeners are allowed and all matching handlers are invoked. Removal uses RCU plus `kref`/completion to wait for in-flight callbacks.
- Risks: heavy concurrency. Many comments explicitly note where `irqsave` could be relaxed only if local-destination requests never run in IRQ context. `handle_registers()` has `BUG()` for CSR regions expected to be hardware-handled, so unsupported controller models must honor that assumption. FCP handler growth uses `krealloc_array(..., GFP_ATOMIC)` and may silently stop adding listeners on allocation failure.
- Study notes: split timeout is programmable via CSR writes handled internally. Module init registers bus, chrdev, built-in address handlers, and two textual descriptors (`Linux Firewire`, `Juju`) contributing to generated config ROMs.

## `sources/bpf-next/drivers/firewire/core.h`
- Purpose: internal umbrella header for the FireWire core, defining controller-driver callbacks, shared constants, inline helpers, node representation, and cross-file function declarations.
- Important symbols: `struct fw_card_driver` is the key controller ABI; `struct fw_node` models topology with flexible `ports[]`; helpers such as `is_next_generation()`, `tcode_is_read_request()`, `cycle_time_to_ohci_tstamp()`, `is_in_fcp_region()`, and `fw_iso_mc_context_create()` encode important shared semantics.
- Dependencies: standard device/DMA/fs/xarray/mm types plus public FireWire kernel headers referenced indirectly by users of this header.
- Integration role: binds the FireWire core translation units together and defines the interface OHCI-like hardware drivers must implement.
- Risks: several semantics live only in comments here, notably DMA enable behavior, callback expectations, and node-generation ordering constraints. Misusing `node_id` with stale `generation` is a recurring correctness hazard acknowledged across the code.
- Study notes: `GAP_COUNT_MISMATCHED`, `BUS_MANAGER_ID_NOT_REGISTERED`, `LOCAL_BUS`, and physical/CSR range constants are core protocol glue used across topology, transaction, and bus-manager logic.

## `sources/bpf-next/drivers/firewire/device-attribute-test.c`
- Purpose: KUnit coverage for FireWire device/unit sysfs attribute logic and modalias ID extraction, included directly into `core-device.c`.
- Important symbols: synthetic ROM fixtures `simple_avc_config_rom[]` and `legacy_avc_config_rom[]`; tests `device_attr_simple_avc()` and `device_attr_legacy_avc()`; suite `firewire-device-attribute`.
- Dependencies: internal static symbols from `core-device.c` such as `fw_device_type`, `fw_unit_type`, `show_immediate()`, `show_text_leaf()`, `config_rom_attributes`, and `get_modalias_ids()`, plus KUnit APIs.
- Integration role: validates the two config-ROM layout paths supported by `core-device.c`: straightforward root/unit descriptors and legacy AV/C vendor-directory layout. It directly exercises sysfs attribute show helpers rather than going through registered devices.
- Risks: because it is included textually, it depends on private static symbols and cannot be built standalone. The fixture `config_rom_length` fields are assigned `sizeof(array)` rather than explicit quadlet counts, so the tests only work because the exercised helpers do not use that field in the checked paths.
- Study notes: the tests explicitly document a Sony-like quirk indirectly via vendor/model descriptor expectations and verify that unit-level IDs merge information from root/vendor/unit directories as implemented by `get_modalias_ids()`.
