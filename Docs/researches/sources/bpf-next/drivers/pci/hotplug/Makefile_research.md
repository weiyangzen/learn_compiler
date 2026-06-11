# Research: sources/bpf-next/drivers/pci/hotplug/Makefile

Source group: `group-002954-05bff8eb8c7e`
Grouped report: `Docs/researches/groups/group-002954-05bff8eb8c7e_research.md`

## `sources/bpf-next/drivers/pci/hotplug/Makefile`
- Purpose: build map for PCI hotplug objects, selecting core and controller drivers from Kconfig settings.
- Important symbols/config: `obj-$(CONFIG_HOTPLUG_PCI)` pulls `pci_hotplug.o`; controller targets include `pciehp.o`, `acpiphp.o`, `shpchp.o`, `rpaphp.o`, `octep_hp.o`, etc.; composite object lists define each module’s object files.
- Dependencies/integration: comments encode link-order policy, notably native drivers before `acpiphp` and `acpiphp_ibm` after `acpiphp`; `pci_hotplug-objs` conditionally adds CompactPCI and ACPI core pieces.
- Risks/study notes: ordering matters here, not just membership; changing object order can affect driver binding fallback between native and generic ACPI paths.
