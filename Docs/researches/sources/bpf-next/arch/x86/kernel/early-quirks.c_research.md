# Research: sources/bpf-next/arch/x86/kernel/early-quirks.c

Source group: `group-000928-e4c6973b5936`
Grouped report: `Docs/researches/groups/group-000928-e4c6973b5936_research.md`

## `sources/bpf-next/arch/x86/kernel/early-quirks.c`
Runs pre-PCI-subsystem chipset/device quirks by directly scanning config space very early. Major areas are chipset-specific fixups (`nvidia_bugs`, `ati_bugs*`, `via_bugs`, `fix_hypertransport_config`, `intel_remapping_check`), Intel integrated-graphics stolen-memory reservation via `intel_graphics_quirks()`, Apple AirPort reset, and the dispatcher over `early_qrk[]`. Dependencies include direct PCI config helpers, ACPI timer-override policy, e820 mutation, HPET/iommu/irq-remapping globals, early MMIO remap, and many chipset register definitions. Integration role is invasive pre-init hardware workaround plumbing; risks are hardcoded register pokes before normal drivers exist, device-ID table drift, and recursive bus probing on bridges. Study note: the Intel stolen-memory path mutates E820 very early so later MMIO/resource assignment does not trample hidden graphics RAM.
