# Research: sources/bpf-next/drivers/xen/xen-pciback/vpci.c

Source group: `group-003521-bce6b9e597f6`
Grouped report: `Docs/researches/groups/group-003521-bce6b9e597f6_research.md`

## `sources/bpf-next/drivers/xen/xen-pciback/vpci.c`
- Purpose: backend implementation that presents exported host PCI devices on a synthetic single-root virtual PCI bus to the guest.
- Important symbols: `struct vpci_dev_data`, per-virtual-slot `dev_list[32]`, `__xen_pcibk_add_pci_dev`, `__xen_pcibk_get_pci_dev`, `__xen_pcibk_get_pcifront_dev`, exported `xen_pcibk_vpci_backend`.
- Allocation policy: groups multifunction host devices onto the same virtual slot, except VFs at function 0 are isolated to avoid guest enumeration issues; non-bridge devices only.
- Dependencies: Linux list/mutex/PCI APIs plus generic pciback hooks from `pciback.h`.
- Integration role: used when xenbus selects the default `vpci` backend; it maps between guest-visible `(domain=0,bus=0,devfn)` and actual seized host devices for request routing and AER notifications.
- Risks: slot space is capped at 32; if no free slot exists export fails; mapping is list-based and linear; release paths rely on `pcistub_put_pci_dev()` for final reset/unassign.
- Study notes: compare `add`, `get`, and `find` methods together; they encode both guest-visible topology and reverse lookup for pcifront/AER.
