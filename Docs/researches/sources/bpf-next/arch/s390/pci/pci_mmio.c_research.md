# Research: sources/bpf-next/arch/s390/pci/pci_mmio.c

Source group: `group-000875-0e8166ea89a0`
Grouped report: `Docs/researches/groups/group-000875-0e8166ea89a0_research.md`

## `sources/bpf-next/arch/s390/pci/pci_mmio.c`
Implements `s390_pci_mmio_write` and `s390_pci_mmio_read` syscalls for user MMIO access, with direct MIO fast paths and PFN-mapped fallback paths. Important helpers are the in-user asm copy routines (`__pcistb_mio_inuser`, `__pcistg_mio_inuser`, `__pcilg_mio_inuser`) plus `follow_pfnmap_*` validation for non-MIO systems; dependencies include s390 secondary-address-space uaccess helpers, VM/VMA APIs, and lower-level zPCI memcpy helpers. Integration role is a user ABI for PCI BAR access on s390; risks are strict length/page-boundary validation, dependence on `have_mio`, and subtle fault propagation across asm/uaccess/VMA paths. Study note: MIO mode avoids PFN lookup entirely.
