## `sources/bpf-next/drivers/pci/probe.c`
- Purpose: core PCI enumeration/setup path for Linux PCI buses and devices. It sizes BARs, reads bridge windows, creates root/child `struct pci_bus` objects, scans devices/functions/bridges, registers host bridges, initializes PCIe capabilities, and wires devices into the generic device model.
- Important symbols: `pci_read_bases()`, `__pci_read_base()`, `pci_read_bridge_*()` decode BARs and bridge apertures; `pci_register_host_bridge()`, `pci_create_root_bus()`, `pci_scan_root_bus_bridge()` build root buses; `pci_scan_child_bus_extend()` and `pci_scan_bridge_extend()` implement two-pass bridge scanning and subordinate bus assignment; `pci_setup_device()` populates `struct pci_dev`; `pci_device_add()` performs later capability/configuration work; global `pci_root_buses` and per-domain bus-number resources track discovered topology.
- Configuration and policy: honors `CONFIG_PCI_DOMAINS_GENERIC`, `CONFIG_PCI_IOV`, `CONFIG_PCIEASPM`, `CONFIG_PCI_IDE`, `CONFIG_PCI_QUIRKS`; respects firmware/platform policies through ACPI/OF helpers, `pcibios_*` weak hooks, `pci_preserve_config()`, MSI-domain lookup, and bus flags like `PCI_BUS_FLAGS_NO_EXTCFG` / `PCI_BUS_FLAGS_NO_MSI`. PCIe tuning behavior depends on global `pcie_bus_config`.
- Dependencies: heavy integration with PCI config-space accessors, resource management, runtime PM, MSI/IRQ domains, OF/ACPI, AER/DPC/ATS/PASID/DOE/Resizable BAR init helpers, and architecture-specific `pcibios_*` callbacks.
- Integration role: this file is the central handoff between firmware-discovered topology and the runtime Linux PCI model. Other PCI subsystems depend on the bus/device objects, BAR resources, capability state, and bus-number windows established here.
- Risks: many paths trust hardware/firmware-reported config-space fields and then apply repair heuristics; bridge rescanning and bus-number assignment are delicate; BAR sizing temporarily disables decode and must avoid logging in that window; mixed 32/64-bit resource handling can leave `IORESOURCE_UNSET` placeholders; capability/config tuning can be topology-sensitive, especially with hotplug, SR-IOV, virtualization, and broken bridges.
- Study notes: follow the lifecycle in order: host bridge registration -> root bus creation -> child bus scan -> `pci_setup_device()` -> `pci_device_add()` -> capability init. The two-pass bridge scan and the distinction between raw BAR probing vs. resource-address translation (`pcibios_bus_to_resource`) are key concepts.

## `sources/bpf-next/drivers/pci/proc.c`
- Purpose: exposes legacy procfs PCI interfaces under `/proc/bus/pci`, including per-device config-space files and the `devices` summary listing.
- Important symbols: `proc_bus_pci_read()` / `proc_bus_pci_write()` perform aligned config-space accesses with PM-runtime guards; `proc_bus_pci_ioctl()` handles controller number and mmap mode selection; `proc_bus_pci_mmap()` maps BARs when supported; `show_device()` formats `/proc/bus/pci/devices`; `pci_proc_attach_device()` / `pci_proc_detach_device()` manage proc entries per discovered device.
- Configuration and policy: `CAP_SYS_ADMIN` gates full config-space reads for safety; `LOCKDOWN_PCI_ACCESS` blocks writes/ioctls/mmap under lockdown; `HAVE_PCI_MMAP` and `HAVE_ARCH_PCI_GET_UNMAPPED_AREA` control mapping support; normal users only get 64 bytes of config space, or 128 for CardBus.
- Dependencies: procfs, seq_file iteration, security lockdown hooks, user-copy helpers, PM-runtime PCI config helpers, architecture PCI mmap support, and `pci_resource_to_user()` for user-visible BAR addresses.
- Integration role: user-facing debugging/compatibility surface layered on top of `struct pci_dev` objects produced by probe/enumeration code.
- Risks: procfs access touches live config space and BAR mappings; safety depends on capability checks, lockdown enforcement, and conservative read-size limits. The interface is compatibility-oriented, so output format changes are constrained.
- Study notes: compare this file’s user-facing access rules with the internal probe paths in `probe.c`; note that mmap only considers standard BARs and rejects `non_mappable_bars` or exclusive iomem regions.

## `sources/bpf-next/drivers/pci/pwrctrl/Kconfig`
- Purpose: defines Kconfig symbols for the PCI power-control subsystem and its drivers.
- Important symbols/configuration: `PCI_PWRCTRL` is the core tristate; `PCI_PWRCTRL_PWRSEQ` selects `POWER_SEQUENCING`; `PCI_PWRCTRL_GENERIC` builds the generic slot/endpoint driver; `PCI_PWRCTRL_TC9563` builds the Toshiba TC9563-specific driver, defaults to module on `ARCH_QCOM`, and depends on `I2C`.
- Dependencies: power-control layers explicitly select `PCI_PWRCTRL`; pwrseq-backed variants select `POWER_SEQUENCING`. Deprecated aliases `HAVE_PWRCTL` and `PCI_PWRCTL_PWRSEQ` preserve older naming.
- Integration role: build-time feature gate for the new `drivers/pci/pwrctrl/` subsystem.
- Risks: deprecated symbols can mask migration issues; `PCI_PWRCTRL` itself has no prompt, so it is intended as an internal dependency rather than a directly user-facing option.
- Study notes: the `compatible`-driven platform drivers in this directory rely on these symbols rather than direct coupling from generic PCI enumeration.

## `sources/bpf-next/drivers/pci/pwrctrl/Makefile`
- Purpose: maps Kconfig selections to objects for the PCI power-control subsystem.
- Important symbols/configuration: `pci-pwrctrl-core.o` is always built when `CONFIG_PCI_PWRCTRL=y/m`; `pci-pwrctrl-pwrseq.o`, `pci-pwrctrl-generic.o`, and `pci-pwrctrl-tc9563.o` are optional leaf modules.
- Dependencies: object naming mirrors Kconfig entries exactly; `pci-pwrctrl-generic.o` is composed from `generic.o`, and the core wrapper from `core.o`.
- Integration role: establishes the build split between reusable power-control core logic and individual drivers.
- Risks: none visible in logic; correctness depends on Kconfig symbol relationships staying aligned with these object rules.
- Study notes: the directory is intentionally modular: common notifier/DT orchestration in `core.o`, device-specific power sequencing in separate drivers.

## `sources/bpf-next/drivers/pci/pwrctrl/core.c`
- Purpose: shared PCI power-control framework for devicetree-described PCI slots/endpoints represented as platform devices. It creates/destroys pwrctrl platform devices, powers them on/off recursively, and coordinates handoff with PCI device enumeration.
- Important symbols: `pci_pwrctrl_init()` initializes the embedded `struct pci_pwrctrl`; `pci_pwrctrl_device_set_ready()` registers a PCI bus notifier so the matching PCI device can reuse the same OF node; `pci_pwrctrl_power_on_devices()` / `pci_pwrctrl_power_off_devices()` recursively sequence platform children; `pci_pwrctrl_create_devices()` / `pci_pwrctrl_destroy_devices()` populate or tear down OF-backed pwrctrl platform devices.
- Configuration and policy: only OF nodes whose `compatible` starts with `"pci"` and that expose PCI supplies directly or through graph-connected remote endpoints are instantiated (`pci_pwrctrl_is_required()`). Power-on requires the driver to be bound first; otherwise it returns `-EPROBE_DEFER`.
- Dependencies: OF tree traversal, OF graph endpoints, `of_platform_device_create()`, platform-device lifetime helpers, PCI core bus notifier, and the `struct pci_pwrctrl` API from `<linux/pci-pwrctrl.h>`.
- Integration role: bridge layer between static devicetree topology and dynamic PCI discovery. It lets power-control drivers exist as platform devices before the actual PCI function is enumerated, while preventing duplicate OF-node pin ownership by marking the later PCI device as `of_node_reused`.
- Risks: ordering is subtle. The framework assumes a particular bind/power/rescan sequence and uses notifier side effects plus probe deferral instead of a stronger synchronization mechanism; comments explicitly note the FIXME. Recursive creation/destruction also assumes the OF hierarchy matches intended power domains.
- Study notes: the most important design detail is that platform pwrctrl devices and PCI devices intentionally share the same firmware node. Read `pci_pwrctrl_notify()` and the create/power-on helpers together to understand the lifecycle.

## `sources/bpf-next/drivers/pci/pwrctrl/generic.c`
- Purpose: generic PCI power-control platform driver for simple PCI slots/endpoints powered either by regulators/optional clock or by a `pwrseq` provider.
- Important symbols: `struct slot_pwrctrl` wraps `struct pci_pwrctrl`; `slot_pwrctrl_power_on()` and `_power_off()` choose between `pwrseq` operations and regulator/clock sequencing; `slot_pwrctrl_probe()` discovers resources, initializes the core wrapper, and registers readiness with `devm_pci_pwrctrl_device_set_ready()`.
- Configuration and policy: OF match table includes a generic bridge class node (`"pciclass,0604"`) and a specific Renesas xHCI endpoint (`"pci1912,0014"`). If an OF graph is present, the driver prefers `devm_pwrseq_get(dev, "pcie")`; otherwise it gathers all regulators from the node and an optional unnamed clock.
- Dependencies: power sequencing consumer API, regulator bulk API, clocks, platform driver core, OF graph presence test, and the pwrctrl core framework.
- Integration role: default implementation for nodes that only need straightforward power toggling before PCI enumeration.
- Risks: when using regulators, `clk_prepare_enable()` failure occurs after supplies are enabled and there is no rollback in `slot_pwrctrl_power_on()`. The managed cleanup action frees regulator metadata, not power state; correctness relies on the framework/device lifecycle to power off separately.
- Study notes: this driver shows the minimal contract a pwrctrl provider must satisfy: fill `power_on`/`power_off`, call `pci_pwrctrl_init()`, then mark the device ready.

## `sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-pwrseq.c`
- Purpose: thin wrapper driver for PCI devices whose bring-up is delegated entirely to an external power-sequencer provider.
- Important symbols: `struct pwrseq_pwrctrl` embeds `struct pci_pwrctrl`; `struct pwrseq_pwrctrl_pdata` carries match-specific `target` strings and optional validation; `pwrseq_pwrctrl_probe()` validates the node, acquires the named pwrseq handle, and registers readiness.
- Configuration and policy: current OF matches are Qualcomm wireless devices packaged as PCI functions (`pci17cb,1101`, `1103`, `1107`), all using target `"wlan"`. `pwrseq_pwrctrl_qcm_wcn_validate_device()` rejects old/incomplete DT nodes lacking `vddaon-supply`.
- Dependencies: pwrseq consumer API, platform match-data plumbing, PCI pwrctrl core.
- Integration role: adapter layer allowing existing pwrseq descriptions to participate in the PCI pwrctrl framework without duplicating regulator/GPIO logic in PCI-specific drivers.
- Risks: device support is almost entirely encoded in match data; missing or incomplete DT properties produce `-ENODEV`/probe errors rather than fallback behavior. The wrapper assumes `pwrseq_power_on/off()` fully encapsulate sequencing correctness.
- Study notes: unlike `generic.c`, this file has no direct regulator/clock handling. It is a good example of how the pwrctrl core can front different backend sequencing mechanisms.

## `sources/bpf-next/drivers/pci/pwrctrl/pci-pwrctrl-tc9563.c`
- Purpose: hardware-specific PCI power-control driver for the TC9563 PCIe switch, using regulators, a reset GPIO, and an I2C sideband programming interface to configure the switch before PCI discovery.
- Important symbols: `struct tc9563_pwrctrl` stores supplies, per-port config, reset GPIO, I2C adapter/client; low-level helpers `tc9563_pwrctrl_i2c_read/write()` implement 24-bit BE register addresses plus 32-bit LE register values; higher-level setup includes `tc9563_pwrctrl_disable_port()`, `*_set_l0s_l1_entry_delay()`, `*_set_tx_amplitude()`, `*_set_nfts()`, and `*_disable_dfe()`. `tc9563_pwrctrl_power_on()` performs the full sequencing/programming flow.
- Configuration and policy: OF match is `"pci1179,0623"`. The driver parses an `i2c-parent` phandle plus address cell, six named regulators, `resx` GPIO, and per-port DT properties such as `aspm-l0s-entry-delay-ns`, `aspm-l1-entry-delay-ns`, `toshiba,tx-amplitude-microvolt`, `n-fts`, and `toshiba,no-dfe-support`. Unavailable child nodes cause ports to be disabled.
- Dependencies: I2C core, regulator bulk API, GPIO descriptors, OF child traversal, PCI pwrctrl core, and local PCI header helpers.
- Integration role: specialized pwrctrl provider for a switch that must be configured out-of-band before its PCIe topology can be enumerated correctly.
- Risks: the sequencing logic is register-script-heavy and hardware-specific. Error handling powers off on most failures, but there is no explicit validation of child-node count vs. `TC9563_MAX`; some helper-local arrays are block-scoped C declarations that rely on kernel toolchain support; comments note that offsets are hardcoded because register names are unknown for some power-off steps. The code also assumes no concurrent I2C access.
- Study notes: read this file as a state machine: enable rails -> hold/deassert reset through sideband GPIO registers -> apply per-port tuning/disable scripts -> final deassert. The per-port enum ordering is semantically important because DT child order is mapped directly onto DSP1/DSP2/DSP3/Ethernet.
