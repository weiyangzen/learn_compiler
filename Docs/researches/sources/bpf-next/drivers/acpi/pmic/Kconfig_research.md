# Research: sources/bpf-next/drivers/acpi/pmic/Kconfig

Source group: `group-001034-dc48b737b2ed`
Grouped report: `Docs/researches/groups/group-001034-dc48b737b2ed_research.md`

## `sources/bpf-next/drivers/acpi/pmic/Kconfig`
Purpose: Kconfig surface for ACPI PMIC operation-region support.

Important symbols/configuration:
- Umbrella option `PMIC_OPREGION` gates most Intel/XPower PMIC ACPI opregion drivers.
- Platform-specific booleans select implementations: `BYTCRC_PMIC_OPREGION`, `CHTCRC_PMIC_OPREGION`, `XPOWER_PMIC_OPREGION`, `BXT_WC_PMIC_OPREGION`, `CHT_WC_PMIC_OPREGION`, `CHT_DC_TI_PMIC_OPREGION`.
- `TPS68470_PMIC_OPREGION` is outside the umbrella and depends on `INTEL_SKL_INT3472`.

Dependencies/integration:
- Options depend on PMIC/MFD drivers such as `INTEL_SOC_PMIC`, `MFD_AXP20X_I2C`, or specific Intel PMIC variants.
- Help text emphasizes these are ACPI operation-region providers needed before dependent devices probe.

Risks:
- Several configs are `bool`, not modules, because opregion handlers must exist early; build-time enablement is therefore architectural.
- Dependency mismatches can silently omit AML-required opregion providers and break dependent devices.

Study notes:
- `TPS68470_PMIC_OPREGION` also covers clocks and regulators for camera modules, not just simple power rails.
