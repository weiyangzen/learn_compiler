# Research: sources/bpf-next/drivers/xen/xen-pciback/pciback.h

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/pciback.h`
- Purpose: shared ABI/header for Xen PCI backend pieces, defining backend device state, per-PCI bookkeeping, backend abstraction hooks, and exported helper APIs.
- Important symbols: `DRV_NAME`, flag bits `_PDEVF_op_active`, `_PCIB_op_pending`, `_EOI_pending`; `struct xen_pcibk_device`; `struct xen_pcibk_dev_data`; `struct xen_pcibk_backend`.
- Backend abstraction: `xen_pcibk_backend` lets xenbus choose between virtual PCI topology (`vpci`) and passthrough topology, with hooks for init/free/find/publish/release/add/get.
- Dependencies: Linux PCI/IRQ/workqueue APIs, Xen event channels, Xen PCI shared ring ABI from `xen/interface/io/pciif.h`, Xenbus device model.
- Integration role: inline helpers route frontend requests and device publishing through the selected backend implementation without exposing topology policy to callers.
- Risks: many callers assume `xen_pcibk_backend` and `pci_get_drvdata(dev)` are initialized; behavior differs materially by backend selection, so tracing calls across inline wrappers matters.
- Study notes: understand `xen_pcibk_device` as the per-xenbus-connection object and `xen_pcibk_dev_data` as the per-host-PCI-device object.
