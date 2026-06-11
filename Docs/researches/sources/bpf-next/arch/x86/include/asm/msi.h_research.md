# Research: sources/bpf-next/arch/x86/include/asm/msi.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/msi.h`
- Purpose: x86 MSI format definitions and allocation hook declarations.
- Key symbols/config: `pci_msi_prepare()`, packed bitfield structs `arch_msi_msg_data_t`, `arch_msi_msg_addr_lo_t`, `arch_msi_msg_addr_hi_t`, `X86_MSI_BASE_ADDRESS_{LOW,HIGH}`, `x86_msi_msg_get_destid()`, supported/required MSI flag masks.
- Dependencies/integration: used by IRQ domain/MSI code to build APIC-format MSI messages, including DMAR remapping variants.
- Risks: packed bitfield layout is hardware protocol; endianness/compiler packing assumptions matter.
- Study notes: the unioned address/data layouts show both normal APIC and DMAR-remapped MSI encodings.
