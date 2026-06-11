# Research: sources/bpf-next/drivers/pci/pwrctrl/core.c

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/pwrctrl/core.c`
- Purpose: shared PCI power-control framework for devicetree-described PCI slots/endpoints represented as platform devices. It creates/destroys pwrctrl platform devices, powers them on/off recursively, and coordinates handoff with PCI device enumeration.
- Important symbols: `pci_pwrctrl_init()` initializes the embedded `struct pci_pwrctrl`; `pci_pwrctrl_device_set_ready()` registers a PCI bus notifier so the matching PCI device can reuse the same OF node; `pci_pwrctrl_power_on_devices()` / `pci_pwrctrl_power_off_devices()` recursively sequence platform children; `pci_pwrctrl_create_devices()` / `pci_pwrctrl_destroy_devices()` populate or tear down OF-backed pwrctrl platform devices.
- Configuration and policy: only OF nodes whose `compatible` starts with `"pci"` and that expose PCI supplies directly or through graph-connected remote endpoints are instantiated (`pci_pwrctrl_is_required()`). Power-on requires the driver to be bound first; otherwise it returns `-EPROBE_DEFER`.
- Dependencies: OF tree traversal, OF graph endpoints, `of_platform_device_create()`, platform-device lifetime helpers, PCI core bus notifier, and the `struct pci_pwrctrl` API from `<linux/pci-pwrctrl.h>`.
- Integration role: bridge layer between static devicetree topology and dynamic PCI discovery. It lets power-control drivers exist as platform devices before the actual PCI function is enumerated, while preventing duplicate OF-node pin ownership by marking the later PCI device as `of_node_reused`.
- Risks: ordering is subtle. The framework assumes a particular bind/power/rescan sequence and uses notifier side effects plus probe deferral instead of a stronger synchronization mechanism; comments explicitly note the FIXME. Recursive creation/destruction also assumes the OF hierarchy matches intended power domains.
- Study notes: the most important design detail is that platform pwrctrl devices and PCI devices intentionally share the same firmware node. Read `pci_pwrctrl_notify()` and the create/power-on helpers together to understand the lifecycle.
