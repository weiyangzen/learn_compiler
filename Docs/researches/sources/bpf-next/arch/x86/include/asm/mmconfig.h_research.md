# Research: sources/bpf-next/arch/x86/include/asm/mmconfig.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mmconfig.h`
- Purpose: PCI MMCONFIG enablement hooks, especially AMD/fam10h quirks.
- Key symbols/config: `fam10h_check_enable_mmcfg()`, `check_enable_amd_mmconf_dmi()`, stubbed out without `CONFIG_PCI_MMCONFIG`.
- Dependencies/integration: early PCI config-space setup.
- Risks: build-time only here; runtime logic lives elsewhere.
- Study notes: this is a feature hook header, not implementation.
