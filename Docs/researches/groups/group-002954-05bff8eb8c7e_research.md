## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-ntb.c`
- Purpose: EPF driver that turns a SoC with two PCIe endpoint controllers into an NTB bridge, exposing config/scratchpad/doorbell/memory-window BARs so two hosts can communicate through the device.
- Important symbols/config: `struct epf_ntb`, per-interface `struct epf_ntb_epc`, shared control ABI `struct epf_ntb_ctrl`; command protocol uses `COMMAND_*`, `COMMAND_STATUS_*`, `LINK_STATUS_UP`; configfs attributes expose `spad_count`, `db_count`, `num_mws`, `mw1..mw4`.
- Dependencies/integration: built on EPC/EPF helpers such as `pci_epc_set_bar()`, `pci_epc_map_addr()`, `pci_epc_map_msi_irq()`, `pci_epf_alloc_space()`; bind path is `epf_ntb_bind() -> epf_ntb_epc_create() -> BAR discovery -> config/SPAD alloc -> per-interface init`; runtime host control is polled by `epf_ntb_cmd_handler()` on a dedicated workqueue every 5 ms.
- Risks/study notes: cleanup loops in `epf_ntb_free_peer_mem()`, `epf_ntb_db_mw_bar_clear()`, and related helpers stop at `bar < BAR_MW4`, so BAR_MW4 is not cleared/freed; `COMMAND_CONFIGURE_MW` trusts `argument` as MW index with no explicit bounds check beyond array/bar use; MSI-X path depends on live reads of the in-memory MSI-X table and EPC alignment rules, so controller feature mismatches are a key study point.

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-test.c`
- Purpose: generic EPF test driver exposing a command register block so a host can trigger IRQ, read, write, copy, doorbell, and BAR subrange mapping tests against endpoint functionality.
- Important symbols/config: `struct pci_epf_test_reg` is the on-wire register ABI; command bits are `COMMAND_*`, result bits are `STATUS_*`, feature bits are `CAP_*`, and DMA selection uses `FLAG_USE_DMA`; configfs lets users override `bar0_size..bar5_size` before binding.
- Dependencies/integration: uses EPC memory mapping helpers (`pci_epc_mem_map()/unmap()`), BAR programming, MSI/MSI-X/INTx raise paths, DMAEngine for optional transfers, and the MSI doorbell helper library from `pci-ep-msi.c`; event callbacks (`epc_init`, `epc_deinit`, `link_up`, `link_down`) drive start/stop behavior.
- Risks/study notes: `pci_epf_test_cmd_handler()` treats `reg->command` as a single exact value even though commands are defined as bit flags, so multi-bit command combinations are unsupported; throughput logging measures only the last chunk’s timing while printing total bytes, which can skew reported rates for segmented mappings; doorbell enable temporarily repoints an inbound BAR and relies on a later `pci_epc_set_bar()` restore rather than `clear_bar()`.

## `sources/bpf-next/drivers/pci/endpoint/functions/pci-epf-vntb.c`
- Purpose: EPF NTB variant that bridges a real PCIe RC to a virtual NTB device inside the endpoint system, combining an endpoint-function driver, a synthetic PCI bus/device, and an `ntb_dev` implementation.
- Important symbols/config: local state lives in `struct epf_ntb`; control ABI is its own `struct epf_ntb_ctrl`; BAR roles are `BAR_CONFIG`, `BAR_DB`, `BAR_MW1..4`; configfs exposes standard NTB sizing plus `vbus_number`, `vntb_pid`, `vntb_vid`, and explicit BAR assignments.
- Dependencies/integration: uses EPC/EPF APIs for BAR programming and outbound windows, `pci-ep-msi` for MSI-backed doorbells, `ntb_register_device()` for the virtual NTB side, and a minimal virtual PCI bus (`pci_space`, `vpci_ops`, `vpci_scan_bus()`) so a local PCI driver can bind.
- Risks/study notes: MW configuration does not validate `reg->size` against `mws_size[]`; interrupt setup requests a fixed 16 MSIs regardless of configured `db_count`; `vntb_epf_peer_db_set()` computes an MSI number with extra `+1` adjustments, which looks easy to get wrong; doorbells can fall back from MSI-backed delivery to polled memory writes, so behavior and latency differ materially by platform capability.

## `sources/bpf-next/drivers/pci/endpoint/pci-ep-cfs.c`
- Purpose: configfs control plane for the PCI endpoint subsystem, creating controller groups, function groups, per-function primary/secondary link points, and generic EPF header/interrupt attributes.
- Important symbols/config: `struct pci_epf_group` wraps an EPF instance plus `primary`/`secondary` subgroups; `struct pci_epc_group` tracks an EPC and its `start` state; configfs attributes cover header fields (`vendorid`, `deviceid`, class codes, etc.) and interrupt counts (`msi_interrupts`, `msix_interrupts`).
- Dependencies/integration: links configfs items to runtime objects via `pci_epc_add_epf()/remove_epf()`, `pci_epf_bind()/unbind()`, and `pci_epc_notify_pending_init()`; function-type-specific subgroups are added through the EPF driver’s `add_cfs()` callback.
- Risks/study notes: link/unlink operations call `pci_epf_bind()` on each interface attach, so multi-interface EPFs must tolerate partial binding until both sides are present; `drop_link` warns if an EPC is started, making lifecycle ordering important; object naming is IDR-backed (`<function-name>.<index>`), so external scripts should not assume stable instance numbers across recreation.

## `sources/bpf-next/drivers/pci/endpoint/pci-ep-msi.c`
- Purpose: helper library for allocating MSI-backed “doorbell” interrupts for EPFs and capturing the resulting MSI messages for later use by endpoint-side code.
- Important symbols/config: `pci_epf_alloc_doorbell()`, `pci_epf_free_doorbell()`, and internal callback `pci_epf_write_msi_msg()`; state is stored in `epf->db_msg[]` with `virq` and captured `struct msi_msg`.
- Dependencies/integration: requires an immutable parent MSI domain from the EPC parent device, uses `platform_device_msi_init_and_alloc_irqs()`, and writes messages back into the first EPF attached to the EPC.
- Risks/study notes: explicitly does not support multiple EPFs on one EPC (`TODO: Multi-EPF support` plus first-entry lookup); `pci_epf_write_msi_msg()` resolves the EPC by device name on each callback and silently returns if lookup fails, so failures may surface as missing doorbell metadata rather than a hard error.

## `sources/bpf-next/drivers/pci/endpoint/pci-epc-core.c`
- Purpose: core EPC library exposing controller lookup, feature queries, BAR programming, address mapping, interrupt APIs, EPF attach/detach, and lifecycle/event notifications.
- Important symbols/config: wrappers like `pci_epc_get_features()`, `pci_epc_set_bar()`, `pci_epc_map_addr()`, `pci_epc_mem_map()`, `pci_epc_set_msi()/set_msix()`, `pci_epc_add_epf()/remove_epf()`, and notification hooks `pci_epc_linkup()`, `pci_epc_init_notify()`, `pci_epc_deinit_notify()`.
- Dependencies/integration: all hardware actions delegate through `epc->ops` under `epc->lock`; configfs registration/removal is tied into `__pci_epc_create()`/`pci_epc_destroy()`; memory mapping helpers pair with the allocator in `pci-epc-mem.c`.
- Risks/study notes: `pci_epc_get_next_free_bar()` returns `BAR_0` when `epc_features` is NULL, which can mask missing-feature errors in callers; BAR validation is strict around size/power-of-two/fixed-vs-resizable/subrange capability, so many EPF bind failures originate here; function numbering is limited by both `BITS_PER_LONG` and `epc->max_functions`.

## `sources/bpf-next/drivers/pci/endpoint/pci-epc-mem.c`
- Purpose: allocator for EPC outbound address windows, supporting one or multiple controller memory windows and handing EPFs aligned physical/virtual mappings.
- Important symbols/config: `pci_epc_multi_mem_init()`, `pci_epc_mem_init()/exit()`, `pci_epc_mem_alloc_addr()`, `pci_epc_mem_free_addr()`, and internal `struct pci_epc_mem` bitmaps keyed by each window’s `phys_base`, `size`, and `page_size`.
- Dependencies/integration: used by higher-level helpers like `pci_epc_mem_map()` and by endpoint functions that need outbound window backing for RC-visible mappings or NTB peer memory.
- Risks/study notes: allocation is first-fit per window with bitmap regions, so fragmentation and large-order failures are possible even when total free space remains; each allocation ioremaps the chosen region independently, so correct free size and matching `phys_addr` are required to release the right bitmap region.

## `sources/bpf-next/drivers/pci/endpoint/pci-epf-core.c`
- Purpose: core EPF bus/library implementing EPF device creation, driver registration, PF/VF association, bind/unbind orchestration, configfs exposure, and BAR memory allocation helpers.
- Important symbols/config: `pci_epf_bind()/unbind()`, `pci_epf_add_vepf()/remove_vepf()`, `pci_epf_alloc_space()`, `pci_epf_assign_bar_space()`, `pci_epf_align_inbound_addr()`, and bus-level pieces `pci_epf_bus_type`, `pci_epf_create()`, `__pci_epf_register_driver()`.
- Dependencies/integration: coordinates EPF drivers with EPC controllers from `pci-epc-core.c`; configfs function groups are auto-created per `pci_epf_device_id`; BAR allocation uses coherent DMA on the EPC parent device and populates `epf->bar[]` or `epf->sec_epc_bar[]`.
- Risks/study notes: PF bind walks and binds all attached VFs first, then the PF, and the shared error path falls back to `pci_epf_unbind()`, so partial VF initialization needs careful review in function drivers; `pci_epf_align_inbound_addr()` assumes BAR-size alignment rather than consulting controller-specific alignment constraints, which is fine for many controllers but not a universal hardware truth.

## `sources/bpf-next/drivers/pci/host-bridge.c`
- Purpose: small host-bridge utility layer for locating the root host bridge for a bus/device and translating between CPU resources and PCI bus regions.
- Important symbols/config: `pci_find_host_bridge()`, `pci_get_host_bridge_device()`, `pci_put_host_bridge_device()`, `pci_set_host_bridge_release()`, `pcibios_resource_to_bus()`, and `pcibios_bus_to_resource()`.
- Dependencies/integration: walks `pci_bus->parent` to the root bus, then uses the root bridge’s `struct pci_host_bridge` window list and per-window offsets for address translation.
- Risks/study notes: translation depends on `bridge->windows` accurately describing the host bridge aperture layout; if no matching window is found, offset stays zero, so callers effectively get identity translation.

## `sources/bpf-next/drivers/pci/hotplug/Kconfig`
- Purpose: Kconfig menu for PCI hotplug support and its platform/controller-specific subdrivers.
- Important symbols/config: top-level `HOTPLUG_PCI` defaults to `y` for `USB4`; notable options include `HOTPLUG_PCI_ACPI`, `HOTPLUG_PCI_PCIE` consumers in the Makefile, platform variants like `HOTPLUG_PCI_POWERNV`, `HOTPLUG_PCI_RPA`, `HOTPLUG_PCI_S390`, and extensions such as `HOTPLUG_PCI_ACPI_AMPERE_ALTRA`.
- Dependencies/integration: many entries are architecture- or firmware-gated (`X86`, `PCI_BIOS`, `ACPI`, `PPC_POWERNV`, `S390`, `HAVE_ARM_SMCCC_DISCOVERY`); help text also documents resulting module names for modular builds.
- Risks/study notes: `HOTPLUG_PCI_ACPI` depends on `HOTPLUG_PCI=y`, so it cannot be built as a module; link/driver behavior later in the tree depends heavily on these booleans, especially ACPI vs native hotplug precedence.

## `sources/bpf-next/drivers/pci/hotplug/Makefile`
- Purpose: build map for PCI hotplug objects, selecting core and controller drivers from Kconfig settings.
- Important symbols/config: `obj-$(CONFIG_HOTPLUG_PCI)` pulls `pci_hotplug.o`; controller targets include `pciehp.o`, `acpiphp.o`, `shpchp.o`, `rpaphp.o`, `octep_hp.o`, etc.; composite object lists define each module’s object files.
- Dependencies/integration: comments encode link-order policy, notably native drivers before `acpiphp` and `acpiphp_ibm` after `acpiphp`; `pci_hotplug-objs` conditionally adds CompactPCI and ACPI core pieces.
- Risks/study notes: ordering matters here, not just membership; changing object order can affect driver binding fallback between native and generic ACPI paths.

## `sources/bpf-next/drivers/pci/hotplug/acpi_pcihp.c`
- Purpose: common ACPI helper code for PCI hotplug platforms, especially firmware handoff (`OSHP`) and detection of ejectable PCI slots.
- Important symbols/config: `acpi_get_hp_hw_control_from_firmware()`, `acpi_pci_check_ejectable()`, `acpi_pci_detect_ejectable()`, internal `acpi_run_oshp()`, and debug knob `debug_acpi`.
- Dependencies/integration: uses PCI host-bridge ACPI root lookup (`acpi_pci_find_root()`), bridge-handle lookup, `_OSC` state from the root bridge, and ACPI namespace walking to find `_EJ0`/`_RMV` ejectable devices.
- Risks/study notes: the code explicitly notes that walking up the ACPI hierarchy to find `OSHP` is “suspect” per the PCI Firmware Spec; failure to obtain OSHP control is non-fatal to kernel boot but blocks OS-side SHPC hotplug ownership.

## `sources/bpf-next/drivers/pci/hotplug/acpiphp.h`
- Purpose: shared internal definitions for the ACPI PCI hotplug driver family.
- Important symbols/config: core structs are `slot`, `acpiphp_bridge`, `acpiphp_slot`, `acpiphp_func`, `acpiphp_context`, and `acpiphp_attention_info`; flags include `SLOT_ENABLED`, `SLOT_IS_GOING_AWAY`, `FUNC_HAS_STA`, `FUNC_HAS_EJ0`.
- Dependencies/integration: ties ACPI namespace objects to PCI hotplug core objects (`struct hotplug_slot`, `struct pci_bus`, `struct pci_dev`) and declares the attention hook registration API used by platform extensions.
- Risks/study notes: slot/function identity and lifetime are spread across linked lists plus ACPI hotplug contexts, so most bugs in this subsystem are likely ownership/refcount/state-sync bugs rather than pure algorithmic issues.

## `sources/bpf-next/drivers/pci/hotplug/acpiphp_ampere_altra.c`
- Purpose: Ampere Altra-specific ACPI hotplug extension that implements attention LED control by issuing SMCCC firmware calls.
- Important symbols/config: firmware protocol constants (`HANDLE_OPEN`, `REQUEST`, `LED_CMD`, `LED_ATTENTION`, `LED_SET_*`), cached UUID words in `led_service_id[]`, and the registered `acpiphp_attention_info` callbacks.
- Dependencies/integration: platform driver binds ACPI ID `AMPC0008`, reads a `uuid` property from firmware, then registers with the generic ACPI hotplug layer via `acpiphp_register_attention()`; runtime LED control uses `pcie_find_root_port()` and `arm_smccc_smc()`.
- Risks/study notes: only `set_attn` is implemented and `get_attn` always fails with `-EINVAL`; firmware interface is hardcoded and opaque, with all failures normalized to `-ENODEV`, so diagnosing platform issues will require firmware-side knowledge or trace instrumentation.
