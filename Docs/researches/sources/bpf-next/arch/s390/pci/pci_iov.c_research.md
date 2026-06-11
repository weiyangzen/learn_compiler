# Research: sources/bpf-next/arch/s390/pci/pci_iov.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_iov.c`
Implements SR-IOV-specific zPCI glue. Core functions are `zpci_iov_map_resources()` for VF BAR parenting, `zpci_iov_find_parent_pf()` to match VFs to PFs on a multifunction zbus using RID/devfn math, `zpci_iov_setup_virtfn()` to link sysfs/`physfn`, and `zpci_iov_remove_virtfn()` for removal; it depends on PCI SR-IOV core helpers and zbus topology. Integration role is to let zPCI VFs participate in Linux PF/VF relationships; main risk is the PF matching heuristic relying on accurate RID/stride semantics and only searching the current zbus. Study note: Linux `vfid` is zero-based while zPCI `vfn` is one-based.
