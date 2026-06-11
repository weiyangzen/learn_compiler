# Research: sources/bpf-next/arch/x86/pci/broadcom_bus.c

Source group: `group-000951-98975022f984`
Grouped report: `Docs/researches/groups/group-000951-98975022f984_research.md`

## `sources/bpf-next/arch/x86/pci/broadcom_bus.c`
- Purpose: Broadcom/ServerWorks CNB20LE host-bridge quirk code that synthesizes root-bus resources directly from bridge registers when ACPI is unavailable.
- Important symbols/configuration: `cnb20le_res()` reads bus numbers plus non-prefetchable, prefetchable, and IO windows; `broadcom_postcore_init()` only runs the quirk when ACPI root support is absent and device IDs match.
- Dependencies: early PCI config helpers, `bus_numa` resource builders, ACPI availability checks, PCI vendor/device IDs.
- Integration role: platform-specific fallback resource enumerator feeding `pci_root_infos`.
- Risks: it hardcodes legacy IDE port windows for bus 0 and depends on undocumented or reverse-engineered register meanings; this is clearly quirk code, not a generic path.
- Study notes: the file is small; the important part is how it converts raw host-bridge register fields into `update_res()` calls.
