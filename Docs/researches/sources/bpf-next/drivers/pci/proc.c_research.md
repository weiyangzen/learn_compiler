# Research: sources/bpf-next/drivers/pci/proc.c

Source group: `group-002962-5ecf038d877d`
Grouped report: `Docs/researches/groups/group-002962-5ecf038d877d_research.md`

## `sources/bpf-next/drivers/pci/proc.c`
- Purpose: exposes legacy procfs PCI interfaces under `/proc/bus/pci`, including per-device config-space files and the `devices` summary listing.
- Important symbols: `proc_bus_pci_read()` / `proc_bus_pci_write()` perform aligned config-space accesses with PM-runtime guards; `proc_bus_pci_ioctl()` handles controller number and mmap mode selection; `proc_bus_pci_mmap()` maps BARs when supported; `show_device()` formats `/proc/bus/pci/devices`; `pci_proc_attach_device()` / `pci_proc_detach_device()` manage proc entries per discovered device.
- Configuration and policy: `CAP_SYS_ADMIN` gates full config-space reads for safety; `LOCKDOWN_PCI_ACCESS` blocks writes/ioctls/mmap under lockdown; `HAVE_PCI_MMAP` and `HAVE_ARCH_PCI_GET_UNMAPPED_AREA` control mapping support; normal users only get 64 bytes of config space, or 128 for CardBus.
- Dependencies: procfs, seq_file iteration, security lockdown hooks, user-copy helpers, PM-runtime PCI config helpers, architecture PCI mmap support, and `pci_resource_to_user()` for user-visible BAR addresses.
- Integration role: user-facing debugging/compatibility surface layered on top of `struct pci_dev` objects produced by probe/enumeration code.
- Risks: procfs access touches live config space and BAR mappings; safety depends on capability checks, lockdown enforcement, and conservative read-size limits. The interface is compatibility-oriented, so output format changes are constrained.
- Study notes: compare this file’s user-facing access rules with the internal probe paths in `probe.c`; note that mmap only considers standard BARs and rejects `non_mappable_bars` or exclusive iomem regions.
