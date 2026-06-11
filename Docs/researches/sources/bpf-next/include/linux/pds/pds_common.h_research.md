# Research: sources/bpf-next/include/linux/pds/pds_common.h

Source group: `group-003797-5b43a7935ae7`
Grouped report: `Docs/researches/groups/group-003797-5b43a7935ae7_research.md`

## `sources/bpf-next/include/linux/pds/pds_common.h`
- Shared PDS-core definitions for driver identity, VIF device types, naming, and client/notification registration APIs.
- Important symbols are `PDS_CORE_DRV_NAME`, `enum pds_core_driver_type`, `enum pds_core_vif_types`, the device-name string macros, and the exported APIs `pdsc_register_notify()`, `pdsc_get_pf_struct()`, `pds_client_register()`, and `pds_client_unregister()`.
- Dependencies include notifier chains and opaque `struct pdsc` / `struct pci_dev` references. This header is the common glue between the core PF driver and PDS clients such as vDPA, LM, vfio, or fwctl users.
- Integration role: gives subdrivers a stable way to name themselves, discover the PF object from a VF PCI function, and obtain/release a `client_id`.
- Risk: `PDS_CORE_ADDR_MASK` uses `PDS_ADDR_LEN`, while this header defines `PDS_CORE_ADDR_LEN`; if there is no alias elsewhere, that is a typo-level build or semantic bug. The VIF type enum and string/device-name macros are also ABI-like and must stay synchronized.
