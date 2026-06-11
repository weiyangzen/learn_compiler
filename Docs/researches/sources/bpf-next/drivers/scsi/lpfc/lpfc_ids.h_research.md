# Research: sources/bpf-next/drivers/scsi/lpfc/lpfc_ids.h

Source group: `group-003226-b40d8a6c0a6a`
Grouped report: `Docs/researches/groups/group-003226-b40d8a6c0a6a_research.md`

## `sources/bpf-next/drivers/scsi/lpfc/lpfc_ids.h`

Purpose: this file defines `lpfc_id_table[]`, the PCI device match table for the `lpfc` driver. It enumerates supported Emulex/Broadcom, ServerEngine, and ATTO-branded adapters so PCI core can bind the driver to matching hardware.

Important symbols/configuration:
- Sole exported data object: `const struct pci_device_id lpfc_id_table[]`.
- Uses vendor/device macros such as `PCI_VENDOR_ID_EMULEX`, `PCI_DEVICE_ID_LANCER_G8_FC`, `PCI_VENDOR_ID_SERVERENGINE`, `PCI_VENDOR_ID_ATTO`, plus subsystem-specific ATTO IDs.
- Most entries use `PCI_ANY_ID` for subsystem vendor/device; ATTO entries constrain both subsystem vendor and subsystem device, suggesting OEM-specific matching.

Dependencies:
- Includes `<linux/pci.h>` for `struct pci_device_id`, `PCI_ANY_ID`, and PCI matching infrastructure.
- Relies on many `PCI_DEVICE_ID_*` and `PCI_VENDOR_ID_*` macros that must be defined elsewhere in the driver or kernel headers.

Integration role:
- This table is typically referenced by the driver’s `pci_driver.id_table`.
- It defines the hardware support matrix across older Emulex chips (`VIPER` through `SAT`), PF/VF variants, later `LANCER` generations (`G6`, `G7`, `G7P`, `G8`), ServerEngine devices, and ATTO rebadged adapters.
- Because this is the driver’s probe gate, missing IDs prevent attach even if the rest of the driver supports the hardware.

Risks:
- Hardware enablement depends entirely on this table being current; new PCI IDs require explicit addition.
- `PCI_ANY_ID` on most entries is permissive and may intentionally accept all subsystem variants, while ATTO entries are narrower; inconsistent matching policy can affect OEM support.
- There is no per-entry driver data field here, so generation-specific behavior must be derived elsewhere from PCI IDs or later capability discovery.

Study notes:
- The table is ordered roughly by hardware family/history, which is useful for mapping product evolution.
- The presence of PF/VF entries aligns with SR-IOV and the virtualization/resource model exposed in `lpfc_hw4.h`.
- For code research, this file is the driver’s supported-device manifest rather than behavior-bearing logic.
