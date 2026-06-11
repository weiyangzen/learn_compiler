# Research: sources/bpf-next/drivers/xen/xen-pciback/xenbus.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/xenbus.c`
- Purpose: Xenbus-facing control plane for Xen PCI backend instances, handling backend allocation, frontend attachment, initial export, hot-add/hot-remove reconfiguration, and teardown.
- Important symbols/config: module param `passthrough`; `alloc_pdev`, `xen_pcibk_attach`, `xen_pcibk_export_device`, `xen_pcibk_reconfigure`, `xen_pcibk_frontend_changed`, `xen_pcibk_driver`, global `xen_pcibk_backend`.
- Backend selection: `xen_pcibk_xenbus_register()` picks `xen_pcibk_vpci_backend` by default or `xen_pcibk_passthrough_backend` if `passthrough=1`.
- Dependencies: Xenbus states/watch APIs, grant-ring mapping (`xenbus_map_ring_valloc`), interdomain evtchn binding, pcistub seize/release helpers, backend abstraction from `pciback.h`.
- Integration role: bridges Xenstore configuration (`num_devs`, `dev-N`, `state-N`, ring refs, evtchn, magic`) to actual host PCI ownership and per-connection runtime state.
- State machine: backend starts in `InitWait`, exports configured devices, publishes roots/vdevs, attaches shared ring/event channel when frontend reaches `Initialised`, then handles reconfigure/closing/closed transitions.
- Risks: many failure paths call `xenbus_dev_fatal`, so Xenstore state can drive teardown quickly; attach/disconnect and reconfigure both take `dev_lock`, and hot-remove relies on correct guest-visible BDF lookup.
- Study notes: this is the orchestration layer; pair it with `pci_stub.c` for physical device ownership and `pciback_ops.c` for post-attachment request serving.
