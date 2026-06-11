# Research: sources/bpf-next/drivers/ufs/host/ufshcd-pci.c

Source group: `group-003396-2dd4c98e5936`
Grouped report: `Docs/researches/groups/group-003396-2dd4c98e5936_research.md`

## `sources/bpf-next/drivers/ufs/host/ufshcd-pci.c`
- Purpose: generic PCI glue for UFS HCI plus several Intel-specific platform variants and a QEMU MCQ variant.
- Important symbols/config: `struct intel_host` caches DSM capabilities, LTR values, debugfs, PM state, and optional reset GPIO; multiple `ufs_intel_*_hba_vops` tailor quirks/caps for CNL/EHL/LKF/ADL/MTL; `ufshcd_pci_tbl[]` is the device binding table.
- Dependencies: PCI core, ACPI DSM, runtime/system PM, PM QoS LTR exposure, debugfs, GPIO, and generic `ufshcd` lifecycle helpers.
- Integration role: `ufshcd_pci_probe()` enables the PCI device, maps BAR0, allocates an HBA, selects vops from PCI ID data, and calls `ufshcd_init()`. Intel hooks adjust link startup, crypto enable, power changes, resets, suspend policy, and resume behavior.
- Risks: mixed generic and Intel-specific logic in one file; DSM reset fallback to GPIO changes power-management semantics (`UFSHCD_CAP_DEEPSLEEP`); LTR writes happen under runtime PM get/put; some init paths overwrite PM levels aggressively.
- Study notes: key paths are `ufs_intel_common_init()`, Intel device-reset handling, and the suspend/restore hooks. QEMU MCQ support is much smaller and mostly configures queue register bases.
