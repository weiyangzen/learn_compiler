# Research: sources/bpf-next/arch/x86/include/asm/fixmap.h

Source group: `group-000914-ea8e2dfdd91a`
Grouped report: `Docs/researches/groups/group-000914-ea8e2dfdd91a_research.md`

## `sources/bpf-next/arch/x86/include/asm/fixmap.h`
Declares x86 fixmap layout and the `enum fixed_addresses` namespace for permanent and boot-time virtual mappings, plus `FIXADDR_*` size/start calculations and fixmap setters. It depends on paging/APIC/vsyscall config, feeds early boot mappings, kmap-local, APIC, GHES, and PCI MMCONFIG; study the config-gated enum ordering carefully because index stability directly affects virtual addresses.
