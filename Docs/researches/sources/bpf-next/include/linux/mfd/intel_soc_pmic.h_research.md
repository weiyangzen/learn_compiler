# Research: sources/bpf-next/include/linux/mfd/intel_soc_pmic.h

Source group: `group-003775-13f360cf1a6a`
Grouped report: `Docs/researches/groups/group-003775-13f360cf1a6a_research.md`

## `sources/bpf-next/include/linux/mfd/intel_soc_pmic.h`
Purpose: common parent-state definition for Intel SoC PMIC drivers across multiple functional interrupt domains. Important symbols: `enum intel_cht_wc_models` for model-specific quirks and `struct intel_soc_pmic` holding master IRQ, regmap, multiple chained `regmap_irq_chip_data *` pointers for power button/TMU/BCU/ADC/charger/critical handlers, SCU IPC link, and model ID. Dependencies/integration: a classic MFD parent header used by function drivers needing access to shared regmap/IRQ topology; also exports `intel_soc_pmic_exec_mipi_pmic_seq_element()` for scripted PMIC writes. Risks/study notes: the structure bakes in several child IRQ domains, so users must null-check optional blocks. Model-specific behavior is encoded as a small enum rather than DMI/ACPI data here, implying higher-level probe code decides the quirk variant.
