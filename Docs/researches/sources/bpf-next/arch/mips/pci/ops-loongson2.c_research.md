# Research: sources/bpf-next/arch/mips/pci/ops-loongson2.c

Source group: `group-000795-40c01f8b4403`
Grouped report: `Docs/researches/groups/group-000795-40c01f8b4403_research.md`

## `sources/bpf-next/arch/mips/pci/ops-loongson2.c`
- Purpose: Loongson PCI config-space access plus CS5536 MSR proxy helpers.
- Key symbols/config: `loongson_pcibios_config_access()` handles type 0/type 1 cycles, with a CS5536 special path that reroutes certain config accesses to `cs5536_pci_conf_read4/write4`. `_rdmsr()` and `_wrmsr()` expose CS5536 MSRs through PCI config registers under `CONFIG_CS5536`.
- Dependencies/integration: depends on Loongson controller registers/macros, optional CS5536 support, and exports `_rdmsr/_wrmsr` for other platform files.
- Risks/study notes: the CS5536 branch is easy to miss but platform-critical. Like Bonito, subword writes require dword RMW, and abort bits are the only error signal.
