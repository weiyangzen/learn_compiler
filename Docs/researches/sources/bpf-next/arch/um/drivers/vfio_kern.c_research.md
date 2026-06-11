# Research: sources/bpf-next/arch/um/drivers/vfio_kern.c

Source group: `group-000898-25d0d371315e`
Grouped report: `Docs/researches/groups/group-000898-25d0d371315e_research.md`

## `sources/bpf-next/arch/um/drivers/vfio_kern.c`
- Purpose: kernel-facing UML VFIO passthrough driver. It turns host VFIO devices into UML virtual PCI devices, manages VFIO container/group lifetimes, exposes config/BAR accessors, and wires MSI-X interrupts into UML IRQ handling.
- Important symbols: `struct uml_vfio_device`, `struct uml_vfio_group`, `uml_vfio_open_device()`, `uml_vfio_release_device()`, MSI-X helpers (`uml_vfio_read_msix_table()`, `uml_vfio_update_msix_cap()`, `uml_vfio_update_msix_table()`), and `uml_vfio_um_pci_ops`.
- Dependencies/integration: sits on top of `vfio_user.*` for ioctl/file-descriptor work, `virt-pci.*` for UML PCI exposure, `irq_kern.h`/`os.h` for IRQ and SIGIO plumbing, and mconsole/cmdline registration for device creation.
- Risks/study notes: MSI-X-only support is explicit; interrupt activation is driven by guest writes to MSI-X table/data and assumes drivers really use MSI-X; failure paths remove list entries and free devices after partial setup, so list/ownership ordering is central when auditing future changes.
