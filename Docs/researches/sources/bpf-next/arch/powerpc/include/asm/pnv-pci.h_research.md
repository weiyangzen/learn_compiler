# Research: sources/bpf-next/arch/powerpc/include/asm/pnv-pci.h

Source group: `group-000815-9a6350878ba7`
Grouped report: `Docs/researches/groups/group-000815-9a6350878ba7_research.md`

## `sources/bpf-next/arch/powerpc/include/asm/pnv-pci.h`
Purpose: PowerNV PCI hotplug and OPAL PCI utility declarations.

Important symbols/configuration: slot-ID encoding macros (`PCI_SLOT_ID`, `PCI_PHB_SLOT_ID`), OPAL presence/power accessors, MSI EOI helper, and the central `struct pnv_php_slot` state machine.

Dependencies: Linux PCI/hotplug/IRQ/device-tree types and `opal-api.h`.

Integration role: supports PCI slot discovery, power control, dynamic DT updates, and hotplug slot object lifetime in PowerNV systems.

Risks: `pnv_php_slot` owns both firmware/device-tree buffers and workqueue/state fields, indicating nontrivial lifecycle; callers must respect `state` transitions and kref-managed ownership.

Study notes: `PNV_PHP_FLAG_BROKEN_PDC` signals platform quirks at slot level; hotplug code tracks both logical bus/device objects and firmware DT fragments via `of_changeset`.
