## `sources/bpf-next/drivers/pci/search.c`
- Purpose: core PCI topology/device lookup helpers plus DMA alias enumeration used by IOMMU/DMA setup and generic PCI callers.
- Important symbols:
  - `pci_bus_sem`: global RW semaphore protecting bus/device list traversal.
  - `pci_for_each_dma_alias()`: walks requester-ID aliases from a device up to root, accounting for explicit DMA aliases, bridge translation boundaries, and PCIe/PCI bridge alias rules.
  - `pci_find_bus()` / `pci_find_next_bus()`: iterate root bus list and recurse into `bus->children`.
  - `pci_get_slot()` / `pci_get_domain_bus_and_slot()`: return refcounted `pci_dev *` lookups by BDF.
  - `pci_get_subsys()`, `pci_get_device()`, `pci_get_device_reverse()`, `pci_get_class()`, `pci_get_base_class()`: ID/class iterators built on `bus_find_device{,_reverse}` and `pci_match_one_device()`.
  - `pci_dev_present()`: non-refcounted presence probe over an ID table.
- Dependencies: `linux/pci.h`, driver-core device iteration, global `pci_root_buses`, PCI ID matching helpers, and refcount helpers like `pci_dev_get()/pci_dev_put()`.
- Integration role: shared infrastructure for enumeration, hotplug-aware traversal, driver matching helpers, and DMA alias resolution used outside this file.
- Risks:
  - Refcount discipline is subtle: iterator-style APIs consume/replace `from` and require callers to `pci_dev_put()` returned devices.
  - `pci_dev_present()` is intentionally racy/stale; it is only a hint.
  - `pci_find_next_bus()` returns a bus pointer after dropping the semaphore, so callers do not get a stable reference.
- Study notes: follow `pci_for_each_dma_alias()` carefully; it encodes bridge-type-specific alias semantics and early-stop behavior at `PCI_DEV_FLAGS_BRIDGE_XLATE_ROOT`.

## `sources/bpf-next/drivers/pci/setup-bus.c`
- Purpose: main PCI bridge-window sizing, resource assignment, optional reallocation, and bridge programming logic for the PCI hierarchy.
- Important symbols:
  - `struct pci_dev_resource`: per-resource tracking node with original state, optional growth (`add_size`), and alignment.
  - `pbus_select_window_for_type()` / `pbus_select_window()`: choose IO/MMIO/prefetch bridge windows based on resource flags and bridge capabilities.
  - `pdev_sort_resources()`: sorts assignable unassigned resources by alignment so large/alignment-heavy BARs go first.
  - `__assign_resources_sorted()`: core assignment engine; tries full assignment including optional growth, selectively releases conflicting assignments, restores saved state, retries required-only assignment, then optional reassign.
  - `pci_setup_bridge_io()`, `pci_setup_bridge_mmio()`, `pci_setup_bridge_mmio_pref()`: write bridge base/limit registers.
  - `pbus_size_io()` / `pbus_size_mem()`: compute required bridge window sizes/alignment, including hotplug reserve and child optional sizes.
  - `pci_assign_unassigned_root_bus_resources()`: multi-round root-bus recovery loop with optional `pci=realloc` behavior and bridge-window release escalation.
  - `pci_do_resource_release_and_resize()`: BAR resize/reassignment helper coordinating ReBAR changes with upstream bridge resizing.
- Dependencies: generic PCI resource APIs from `setup-res.c`, bridge/cardbus helpers, ACPI IOAPIC hookup, SR-IOV helpers, host bridge policy (`size_windows`, `preserve_config`), and architecture hooks like `pcibios_window_alignment()` / `pcibios_setup_bridge()`.
- Integration role: this is the policy engine that turns discovered BAR/window requirements into assigned resources and hardware-programmed bridge apertures.
- Risks:
  - Resource state is mutated speculatively and restored later; save/restore list correctness is critical.
  - Optional resources, hotplug reserves, and SR-IOV growth share the same machinery, so misclassification can waste space or starve required BARs.
  - Bridge-window release/retry logic is complex and depth-sensitive; regressions here can surface only on hotplug or fragmented hierarchies.
- Study notes: the flow is `size bridges -> optionally distribute spare space -> assign resources -> program bridges`; read `__assign_resources_sorted()` and `pci_assign_unassigned_root_bus_resources()` together.

## `sources/bpf-next/drivers/pci/setup-cardbus.c`
- Purpose: CardBus-specific bridge sizing, programming, and bus-number extension logic.
- Important symbols:
  - Tunables `pci_cardbus_io_size` and `pci_cardbus_mem_size`, overridden by boot params parsed in `pci_setup_cardbus()`.
  - `pci_cardbus_resource_alignment()`: alignment policy mirrors reserved CardBus window sizes.
  - `pci_bus_size_cardbus_bridge()`: reserves two IO windows and one or two MEM windows, depending on prefetch support, and can place optional growth into `realloc_head`.
  - `pci_setup_cardbus_bridge()`: programs CardBus IO/MEM base/limit registers from assigned bridge resources.
  - `pci_cardbus_scan_bridge_extend()`: second-pass bus-number assignment for CardBus, with reserved subordinate bus numbers for future hotplugged PCI-to-PCI bridges.
- Dependencies: PCI config-space access, bridge resources defined in `struct pci_dev`, EA fixed bus-number support, and generic bus lookup/add/update helpers.
- Integration role: special-case path used by `setup-bus.c` for CardBus bridges, where window policy and bus numbering differ from normal PCIe/PCI bridges.
- Risks:
  - Prefetch capability is probed by toggling bridge-control bits; behavior assumes compliant hardware.
  - Reserved bus-number logic is conservative and can interact with existing/hotplugged numbering in non-obvious ways.
- Study notes: compare this file with normal bridge handling in `setup-bus.c`; CardBus uses fixed reservations rather than child-resource-driven sizing.

## `sources/bpf-next/drivers/pci/setup-res.c`
- Purpose: low-level PCI resource claim, assignment, release, restore-to-firmware-address, BAR update, and enablement helpers.
- Important symbols:
  - `pci_std_update_resource()`: writes BAR/ROM values back to config space, including 64-bit BAR handling with temporary decode disable.
  - `pci_claim_resource()`: claims an already-programmed resource under its parent window and marks conflicts as `IORESOURCE_UNSET`.
  - `pci_revert_fw_address()`: fallback path that retries firmware’s original BAR address when fresh allocation fails.
  - `pci_align_resource()` / `pcibios_align_resource()`: alignment policy, including tighter packing for MMIO bridge windows.
  - `pci_assign_resource()` / `pci_reassign_resource()`: allocate or expand resources using bridge-window-aware matching rules.
  - `pci_release_resource()`: relinquish parent ownership and mark resource unset.
  - `pci_enable_resources()`: validates assignment/claim state before setting PCI command IO/MEM enable bits.
- Dependencies: resource tree APIs, PCI config-space access, platform hook `pcibios_retrieve_fw_addr()`, bridge-window alignment from `setup-bus.c`, and SR-IOV BAR updater for IOV resources.
- Integration role: execution layer used by bus-sizing/assignment code and by runtime resize paths to actually allocate/claim/program BARs.
- Risks:
  - `IORESOURCE_UNSET`, `IORESOURCE_PCI_FIXED`, and ROM shadow/fixed semantics are easy to mishandle.
  - 64-bit BAR updates are not atomic; the code relies on decode disable when possible to avoid transient conflicts.
  - Firmware-address fallback may succeed only on root buses or within matching bridge windows.
- Study notes: this file contains the resource-state transitions; pair it with `setup-bus.c` to understand policy vs mechanism.

## `sources/bpf-next/drivers/pci/slot.c`
- Purpose: sysfs-backed physical PCI slot object management under `/sys/bus/pci/slots`.
- Important symbols:
  - `pci_slots_kset`: global slot kset exported for other PCI code.
  - sysfs attributes: `address`, `max_bus_speed`, `cur_bus_speed`.
  - `make_slot_name()`: resolves duplicate firmware/user slot names by appending `-N`.
  - `pci_create_slot()`: creates or reuses a `struct pci_slot`, supports placeholder slots (`slot_nr == -1`) and bus-wide slots (`PCI_SLOT_ALL_DEVICES`).
  - `pci_destroy_slot()`: kobject refcount drop.
  - `pci_dev_assign_slot()`: attaches matching devices on a bus to an existing slot object.
- Dependencies: kobject/sysfs infrastructure, `pci_bus_sem` for safe device list updates, `pci_slot_mutex`, and PCI bus speed string helpers.
- Integration role: common slot abstraction for hotplug and platform/firmware slot naming, with stable sysfs ABI.
- Risks:
  - Slot naming must remain ABI-stable; duplicate-name handling is deliberate.
  - Placeholder and bus-wide slots have different matching/display semantics than normal device-number slots.
- Study notes: the kobject release path also clears `dev->slot` for matching devices; slot lifetime is not just sysfs bookkeeping.

## `sources/bpf-next/drivers/pci/switch/Kconfig`
- Purpose: Kconfig entry for PCI switch controller drivers in this subtree.
- Important symbols/configuration:
  - Menu depends on `PCI`.
  - `CONFIG_PCI_SW_SWITCHTEC`: tristate enabling the MicroSemi Switchtec management driver.
- Dependencies: selects no extra symbols here; references documentation for userspace MRPC access.
- Integration role: build-time gate for `switchtec.o`.
- Risks: none in code logic; behavior depends entirely on symbol enablement.
- Study notes: this file shows the driver is optional and user-visible as a management interface, not a fabric-enumeration driver.

## `sources/bpf-next/drivers/pci/switch/Makefile`
- Purpose: build rule for the PCI switch subtree.
- Important symbols/configuration:
  - `obj-$(CONFIG_PCI_SW_SWITCHTEC) += switchtec.o`
- Dependencies: tied directly to the Kconfig symbol above.
- Integration role: single-module compilation unit registration.
- Risks: none beyond Kconfig/build wiring.
- Study notes: useful only to confirm there is one implementation file for this feature set in the subset.

## `sources/bpf-next/drivers/pci/switch/switchtec.c`
- Purpose: management driver for Microsemi/Microchip Switchtec PCIe switches, exposing a character device, sysfs metadata, MRPC command transport, flash/event ioctls, and interrupt-driven event handling.
- Important symbols:
  - Module params: `max_devices`, `use_dma_mrpc`, `nirqs`.
  - `struct switchtec_user`: per-open-file command state, completion queueing, payload buffer, event counter snapshot.
  - MRPC path: `mrpc_queue_cmd()`, `mrpc_cmd_submit()`, `mrpc_complete_cmd()`, `mrpc_timeout_work()`, `mrpc_error_complete_cmd()`. Commands are serialized via `stdev->mrpc_mutex` and `mrpc_queue`.
  - Sysfs attrs expose firmware/device metadata and partition info, with generation-dependent register layouts.
  - IOCTL handlers: flash info/part info, event summary/control, PFF<->port mapping.
  - Interrupts: `switchtec_event_isr()` for events/MRPC completion; optional `switchtec_dma_mrpc_isr()` when DMA MRPC is enabled.
  - Probe/remove: `switchtec_pci_probe()`, `switchtec_pci_remove()`, large PCI ID table covering Gen3/4/5 devices and EFAR PCI100X variants.
- Dependencies: `linux/switchtec.h` / `switchtec_ioctl.h`, PCI core, DMA-coherent memory, char-device core, MMIO register layout structs, MSI/MSI-X/virtual IRQ vectors, and optional NTB module autoloading for bridge-class devices.
- Integration role: userspace control plane for switch firmware and partition/event management, not normal endpoint function I/O.
- Risks:
  - MRPC queueing is single-flight per device; misuse or firmware stalls depend on timeout/error recovery.
  - MMIO layout is generation-sensitive; unsupported generations return `-EOPNOTSUPP`.
  - Event masking/clearing rewrites device registers and assumes index bounds derived from runtime-discovered partition/PFF counts.
  - Removal path must wake blocked readers/writers and invalidate hardware access; `alive` plus queue cleanup is central.
- Study notes: start with lifecycle (`stdev_create` -> `switchtec_init_pci` -> ISR setup -> char device add), then read MRPC state machine, then ioctls/events.

## `sources/bpf-next/drivers/pci/syscall.c`
- Purpose: legacy syscalls for direct PCI config-space read/write from userspace.
- Important symbols:
  - `SYSCALL_DEFINE5(pciconfig_read, ...)`
  - `SYSCALL_DEFINE5(pciconfig_write, ...)`
- Dependencies: PCI config read/write helpers (`pci_user_*`), capability checks, lockdown policy (`security_locked_down(LOCKDOWN_PCI_ACCESS)`), and `pci_get_domain_bus_and_slot()` lookup.
- Integration role: architecture-generic syscall entry points for privileged raw PCI config access on domain 0.
- Risks:
  - Writes are blocked by both `CAP_SYS_ADMIN` and lockdown; reads require `CAP_SYS_ADMIN`.
  - Read syscall writes `0xff/0xffff/0xffffffff` on failure for compatibility with old userspace that ignores return codes.
  - Interface is domain-0-only in this implementation.
- Study notes: very small wrapper layer; interesting mainly for ABI quirks and security gating.

## `sources/bpf-next/drivers/pci/tph.c`
- Purpose: PCIe TLP Processing Hints support, including ACPI-derived Steering Tags, TPH enable/disable, ST-table programming, and save/restore.
- Important symbols:
  - `pci_tph_disabled`: global kernel-parameter-style kill switch controlled by `pci_no_tph()`.
  - ACPI-only path: `union st_info`, `tph_invoke_dsm()`, `tph_extract_tag()`, `pcie_tph_get_cpu_st()` to fetch per-CPU Steering Tags from root-port `_DSM`.
  - `pcie_tph_get_st_table_loc()` / `pcie_tph_get_st_table_size()`: inspect requester capability.
  - `pcie_enable_tph()` / `pcie_disable_tph()`: program requester mode and request type after intersecting device and root-port capability.
  - `pcie_tph_set_st_entry()`: safely disables TPH, updates ST entry in MSI-X or TPH capability space, then re-enables.
  - `pci_tph_init()`, `pci_save_tph_state()`, `pci_restore_tph_state()`: ext-cap save buffer support.
- Dependencies: PCIe extended capability access, MSI-X TPH tag writer, ACPI DSM plumbing, root-port lookup, and fields stored in `struct pci_dev` (`tph_cap`, `tph_mode`, `tph_req_type`, `tph_enabled`).
- Integration role: common PCI core support for drivers/platforms that want TPH steering but need capability negotiation and suspend/reset persistence.
- Risks:
  - ACPI `_DSM` is optional and version/function specific; failure yields no usable tag.
  - ST-table location matters: only capability-space tables are sized/saved here; MSI-X-backed tables use a different writer path.
  - Re-enabling after ST writes assumes requester-state transitions are safe and synchronized with callers.
- Study notes: the enable path computes the effective requester type as the minimum of endpoint and root-port support, which is the key compatibility rule.

## `sources/bpf-next/drivers/pci/trace.c`
- Purpose: translation unit that instantiates PCI tracepoints.
- Important symbols:
  - `#define CREATE_TRACE_POINTS`
  - includes `trace/events/pci.h` and `trace/events/pci_controller.h`
- Dependencies: trace event definitions elsewhere in the tree.
- Integration role: ensures tracepoint symbols are emitted exactly once.
- Risks: minimal; build/link errors would occur if multiple translation units define the same tracepoints.
- Study notes: there is no runtime logic here, only tracepoint instantiation.

## `sources/bpf-next/drivers/pci/tsm.c`
- Purpose: PCI-side integration for TSM/TEE Device Interface Security Protocol workflows, connecting PCI devices to platform `tsm_dev` providers for link authentication and device security management.
- Important symbols:
  - Global coordination: `pci_tsm_rwsem`, `pci_tsm_link_count`, `pci_tsm_devsec_count`.
  - Context discovery: `find_dsm_dev()`, `pf0_dev_get()`, `is_dsm()`, `has_tee()`, `to_pci_tsm_pf0()`.
  - Function walking helpers: `pci_tsm_walk_fns()` / `_reverse()` traverse PFs, VFs, and downstream devices managed by a DSM.
  - Sysfs interface: `connect`, `disconnect`, `bound`, `dsm`, plus `authenticated` attribute and visibility gating via `pci_tsm_attr_group` / `pci_tsm_auth_attr_group`.
  - Binding and guest I/O: `pci_tsm_bind()`, `pci_tsm_unbind()`, `pci_tsm_guest_req()`.
  - Provider lifecycle: `pci_tsm_register()`, `pci_tsm_unregister()`, `pci_tsm_init()`, `pci_tsm_destroy()`.
  - Constructors exported for TSM drivers: `pci_tsm_tdi_constructor()`, `pci_tsm_link_constructor()`, `pci_tsm_pf0_constructor()`, plus DOE transfer helper `pci_tsm_doe_transfer()`.
- Dependencies: `linux/tsm.h`, PCI DOE/CMA mailbox, sysfs groups, KVM attach context for TDIs, and provider callbacks in `struct pci_tsm_ops`.
- Integration role: common PCI framework layer between generic PCI devices and pluggable platform TSM implementations; handles discovery, sysfs control, bind lifetime, and propagation to subordinate functions.
- Risks:
  - Locking is intricate: global RW semaphore plus per-DSM mutex; many paths assume connect/disconnect vs probe/unbind exclusion.
  - DSM discovery rules are topology-sensitive and depend on PF0/upstream-port conventions.
  - Unbind/disconnect walks reverse order to tear down dependent functions safely; partial probe/connect failures can leave some functions unmanaged by design.
- Study notes: conceptually separate “DSM device establishes management context” from “TDI function binds to a guest/KVM”; the code models both.

## `sources/bpf-next/drivers/pci/vc.c`
- Purpose: save/restore and re-enable PCI Virtual Channel capability state across reset/power transitions.
- Important symbols:
  - `pci_vc_do_save_buffer()`: central routine that sizes, saves, or restores VC/VC9/MFVC capability content, including port arbitration tables and per-VC control registers.
  - `pci_vc_load_arb_table()` / `pci_vc_load_port_arb_table()`: request hardware reload of arbitration tables and wait for completion.
  - `pci_vc_enable()`: re-enables a VC, coordinating both ends of the link by matching VC IDs with the upstream device when possible.
  - Public entry points: `pci_save_vc_state()`, `pci_restore_vc_state()`, `pci_allocate_vc_save_buffers()`.
  - `vc_caps[]`: supported extended capability types (`MFVC`, `VC`, `VC9`).
- Dependencies: PCI extended capability access, negotiation-status polling (`pci_wait_for_pending()`), PCIe link topology, and generic ext-cap save buffer infrastructure.
- Integration role: one slice of PCI device state preservation, specifically for advanced VC arbitration/control config that is not covered by generic BAR/MSI save logic.
- Risks:
  - Buffer layout must exactly match capability structure sizing; the code reuses the same walker for sizing and save/restore to reduce drift.
  - Restore ordering matters: port control first, tables next, per-VC control last, with explicit table reloads and negotiation waits.
  - Upstream-link coordination is best-effort; missing/mismatched link-side capabilities fall back to downstream-only enable.
- Study notes: this file is mostly about preserving opaque hardware tables; understanding the two arbitration-table types is the key.

## `sources/bpf-next/drivers/pci/vgaarb.c`
- Purpose: VGA arbitration core plus `/dev/vga_arbiter` userspace interface for coordinating legacy VGA IO/MEM decode ownership among multiple GPUs.
- Important symbols:
  - `struct vga_device`: tracks a VGA device’s current decode state, ownership, locks, bridge-control capability, and optional driver callback.
  - Global state: `vga_list`, `vga_default`, `vga_count`, `vga_decode_count`, `vga_wait_queue`, `vga_arbiter_used`.
  - Arbitration internals: `__vga_tryget()` steals/enables legacy resources across devices and bridges; `__vga_put()` releases locks lazily.
  - Public API: `vga_get()`, `vga_put()`, `vga_set_legacy_decoding()`, `vga_client_register()`, `vga_default_device()`, `vga_set_default_device()`, `vga_remove_vgacon()`.
  - Enumeration/defaulting: `vga_arbiter_add_pci_device()`, `vga_arbiter_del_pci_device()`, `vga_is_boot_device()`, bridge-sharing analysis.
  - Userspace char device parses text commands: `target`, `lock`, `trylock`, `unlock`, `decodes`; read reports current target state; poll wakes on global VGA-state changes.
- Dependencies: PCI core, console/vgacon infrastructure, ACPI/sysfb hints for boot-device selection, miscdevice, and PCI bus notifier events for hotplug/add/remove.
- Integration role: compatibility/security layer for old legacy VGA resources on multi-GPU systems, bridging kernel GPU drivers and userspace X/other consumers.
- Risks:
  - Arbitration merges IO and MEM when devices are on different bus segments because bridge VGA forwarding is coarse-grained.
  - Userspace protocol is ad hoc text parsing and has legacy quirks; correctness depends on per-file lock accounting cleanup.
  - Default-device selection is heuristic and platform-biased (firmware FB, legacy decode, integrated GPU, then others).
- Study notes: the distinction between `decodes`, `owns`, and `locks` is central: decode ability, currently enabled routing, and currently reserved ownership are separate states.
