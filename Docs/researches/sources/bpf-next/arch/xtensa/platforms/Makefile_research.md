# Research: sources/bpf-next/arch/xtensa/platforms/Makefile

Source group: `group-000958-5d0667b87d22`
Grouped report: `Docs/researches/groups/group-000958-5d0667b87d22_research.md`

## `sources/bpf-next/arch/xtensa/platforms/Makefile`
- Purpose: selects Xtensa platform subdirectories.
- Key symbols/config: supports `xt2000`, `iss`, and `xtfpga` via Kconfig platform options.
- Dependencies/integration: platform hooks used from generic arch code are provided by one selected subplatform.
- Risks/study notes: this repository subset only exposes the ISS platform implementation details.
