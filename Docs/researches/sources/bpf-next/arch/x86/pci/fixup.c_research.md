# Research: sources/bpf-next/arch/x86/pci/fixup.c

Source group: `group-000952-ebec6a74344b`
Grouped report: `Docs/researches/groups/group-000952-ebec6a74344b_research.md`

## `sources/bpf-next/arch/x86/pci/fixup.c`
- Purpose: x86 PCI quirk table for device-, bridge-, DMI-, and suspend/resume-specific hardware workarounds; almost every function is registered through `DECLARE_PCI_FIXUP_*` for a particular probe phase.
- Important symbols: many small one-off fixups plus a few larger mechanisms: `pcie_rootport_aspm_quirk()` with `quirk_pcie_aspm_ops`/`quirk_aspm_offset[]`, `pci_amd_enable_64bit_bar()`, `rs690_fix_64bit_dma()`, ChromeOS L1SS save/restore state, AMD PME suspend/resume masking, and DMI tables for machine-specific behavior.
- Dependencies/config: uses PCI core config helpers, DMI matching, suspend hooks, HPET globals, AMD SMN access, `CONFIG_HPET_TIMER`, `CONFIG_PHYS_ADDR_T_64BIT`, `CONFIG_AMD_NODE`, and `CONFIG_SUSPEND`.
- Integration role: runs after generic enumeration to correct BAR semantics, IRQs, PME support, bridge transparency, MMIO windows, ROM shadowing, ASPM writes, DMA reachability, and power-state policy before normal drivers rely on device state.
- Risks/study notes: many fixes directly write undocumented config bytes or global bridge state; ordering matters because the macros bind to `EARLY`, `HEADER`, `FINAL`, `RESUME`, `SUSPEND`, etc. The file is a catalog of “policy by exception,” so when debugging odd PCI behavior on x86, check whether a quirk silently changed the device first.
