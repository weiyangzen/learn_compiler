# Research: sources/bpf-next/arch/x86/platform/intel-mid/pwr.c

Source group: `group-000953-a64d2a2a0611`
Grouped report: `Docs/researches/groups/group-000953-a64d2a2a0611_research.md`

## `sources/bpf-next/arch/x86/platform/intel-mid/pwr.c`
PCI driver for Intel MID PWRMU, managing south-complex device power states through MMIO registers and SCU commands instead of plain PCI PMCSR writes. Important symbols are the PM register/bit macros, `mid_pwr_wait*()`, `intel_mid_pci_{set,get}_power_state()`, LSS mapping via vendor capability, and SoC-specific initial-state tables. Notable risk: `intel_mid_pci_set_power_state()` logs `ret` but always returns `0`, which hides failures from callers; also the logic is sensitive to shared-device cache accuracy and firmware command completion.
