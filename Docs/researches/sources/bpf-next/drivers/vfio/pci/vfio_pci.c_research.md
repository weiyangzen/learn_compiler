# Research: sources/bpf-next/drivers/vfio/pci/vfio_pci.c

Source group: `group-003470-432149da14fc`
Grouped report: `Docs/researches/groups/group-003470-432149da14fc_research.md`

## `sources/bpf-next/drivers/vfio/pci/vfio_pci.c`
Purpose: generic `vfio-pci` driver entry point providing module parameters, denylist enforcement, probe/remove, SR-IOV configuration, and base VFIO device ops setup. Important symbols/configuration: module params `ids`, `nointxmask`, `disable_vga`, `disable_idle_d3`, `enable_sriov`, `disable_denylist`; denylist helpers; `vfio_pci_open_device`; and driver registration/init code. Dependencies/integration: sits on `vfio_pci_core`, optional Intel IGD helpers, and generic PCI driver registration; vendor-specific VFIO drivers in sibling directories are separate alternatives, not extensions of this file. Risks/study notes: denylist bypass is explicitly security-sensitive; dynamic ID parsing affects probe scope at module load; most heavy lifting is delegated to `vfio_pci_core`, so this file is mainly policy and registration glue.
