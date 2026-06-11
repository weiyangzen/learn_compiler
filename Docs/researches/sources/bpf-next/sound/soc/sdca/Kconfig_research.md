# Research: sources/bpf-next/sound/soc/sdca/Kconfig

Source group: `group-004383-4db0184d1be9`
Grouped report: `Docs/researches/groups/group-004383-4db0184d1be9_research.md`

## `sources/bpf-next/sound/soc/sdca/Kconfig`
- Purpose: Kconfig entry point for the SoundWire SDCA stack, splitting core library support, optional HID/IRQ/FDL helpers, and class/class-function drivers.
- Key symbols/config: `SND_SOC_SDCA` is the base tristate and selects `AUXILIARY_BUS`; `SND_SOC_SDCA_CLASS` depends on `SOUNDWIRE`, `ACPI`, HID visibility, and pulls in FDL/HID/IRQ plus `REGMAP_SOUNDWIRE`; `SND_SOC_SDCA_CLASS_FUNCTION` selects `REGMAP_SOUNDWIRE_MBQ`.
- Dependencies/integration: the optional booleans gate object inclusion in the Makefile and allow the core library to build without every higher-level feature.
- Risks/study notes: `SND_SOC_SDCA_OPTIONAL` provides “built-in or absent” semantics for downstream users; HID dependency expressions are nontrivial and matter for linkability when `HID` is modular or built-in.
