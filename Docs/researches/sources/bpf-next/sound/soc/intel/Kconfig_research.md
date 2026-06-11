# Research: sources/bpf-next/sound/soc/intel/Kconfig

Source group: `group-004356-84d3bc4f8601`
Grouped report: `Docs/researches/groups/group-004356-84d3bc4f8601_research.md`

## `sources/bpf-next/sound/soc/intel/Kconfig`
- Purpose: top-level Kconfig for Intel ASoC support in this subtree, spanning SST-era DSP platforms, ACPI matching helpers, Keembay, AVS, and board/codec submenus.
- Important symbols/configuration: `SND_SOC_INTEL_SST_TOPLEVEL` gates older SST drivers; `SND_SOC_INTEL_CATPT`, `SND_SST_ATOM_HIFI2_PLATFORM_{PCI,ACPI}`, `SND_SOC_ACPI_INTEL_MATCH`, `SND_SOC_INTEL_KEEMBAY`, and `SND_SOC_INTEL_AVS` define major platform families; it also sources `sound/soc/intel/avs/boards/Kconfig` and `sound/soc/intel/boards/Kconfig`.
- Dependencies: many entries depend on `X86`, `PCI`, `ACPI`, `COMMON_CLK`, or debug features, and select a broad set of Intel DSP/HDA/ACPI helper subsystems.
- Integration role: orchestration layer for the Intel audio stack rather than a driver implementation; it determines which large subdirectories participate in the build.
- Risks: config relationships are nontrivial, especially mutual exclusion and platform overlap between legacy SST and SOF flows. The help text documents some of this, but actual behavior spans sourced submenus not shown here.
- Study notes: in this subset, the visible source implementation tie-in is mainly the Atom Makefile; the Kconfig mostly maps the larger Intel architecture layout.
