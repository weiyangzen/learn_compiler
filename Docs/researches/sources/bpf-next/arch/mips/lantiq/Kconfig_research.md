# Research: sources/bpf-next/arch/mips/lantiq/Kconfig

Source group: `group-000791-96cb93fed864`
Grouped report: `Docs/researches/groups/group-000791-96cb93fed864_research.md`

## `sources/bpf-next/arch/mips/lantiq/Kconfig`
Purpose: top-level Kconfig for MIPS Lantiq SoCs, selecting SoC families, builtin DTB behavior, and PCI support.

Important symbols/configuration: `SOC_AMAZON_SE`, `SOC_XWAY`, `SOC_FALCON`; `SOC_TYPE_XWAY` is a hidden umbrella; builtin DT selection is via `LANTIQ_DT_NONE` and `DT_EASY50712`; `PCI_LANTIQ` is only available on `SOC_XWAY && PCI`.

Dependencies/integration: drives which subdirectories are built and which platform capabilities get selected (`PINCTRL_*`, `MFD_*`, `HAVE_PCI`, `BUILTIN_DTB`). The builtin-DTB choice directly supports old bootloaders not passing a DTB.

Risks: very little validation beyond Kconfig constraints; board support is narrow in this subset, especially builtin DT.

Study notes: this file defines the compilation matrix for the rest of `arch/mips/lantiq/*`.
