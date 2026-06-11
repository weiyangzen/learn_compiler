# Research: sources/bpf-next/arch/x86/pci/Makefile

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/Makefile`
- Purpose: build manifest for x86 PCI support objects.
- Important symbols/configuration: object inclusion is driven by config options such as `CONFIG_PCI_BIOS`, `CONFIG_PCI_MMCONFIG`, `CONFIG_PCI_DIRECT`, `CONFIG_ACPI`, `CONFIG_AMD_NB`, `CONFIG_PCI_CNB20LE_QUIRK`, and platform-specific toggles like `CONFIG_X86_INTEL_CE`.
- Dependencies: selects `mmconfig_$(BITS).o`, always builds common infrastructure (`common.o`, `early.o`, `bus_numa.o`, etc.), and adds debug define via `ccflags-$(CONFIG_PCI_DEBUG) += -DDEBUG`.
- Integration role: declares which arch/x86 PCI discovery/config-access backends are compiled into the kernel.
- Risks: feature availability is highly config-dependent; some source files in this subset are dead unless the matching Kconfig is enabled.
- Study notes: use this file to understand which PCI paths can coexist and which are fallback/platform-specific.
