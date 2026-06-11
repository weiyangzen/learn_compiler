# Research: sources/bpf-next/drivers/mmc/host/sdhci-acpi.c

Source group: `group-002321-45bbcac7b859`
Grouped report: `Docs/researches/groups/group-002321-45bbcac7b859_research.md`

## `sources/bpf-next/drivers/mmc/host/sdhci-acpi.c`
- Purpose: Generic ACPI glue for SDHCI hosts, with vendor/SoC-specific slot descriptors for Intel, Qualcomm, and AMD controllers plus DMI-based platform quirks.
- Important symbols/configuration: `struct sdhci_acpi_slot` describes per-ACPI-ID quirks, caps, PM policy, and callbacks; `struct sdhci_acpi_host` wraps the core `sdhci_host`. `sdhci_acpi_uids[]` is the main device-to-slot mapping table. Intel DSM support is encapsulated by `struct intel_host`, `intel_dsm_*()`, and `intel_start_signal_voltage_switch()`. AMD HS400 handling is customized by `amd_set_ios()`, `amd_sdhci_execute_tuning()`, `amd_sdhci_reset()`, and DLL management.
- Dependencies: SDHCI core, ACPI/DMI subsystems, MMC GPIO helpers, runtime PM, optional x86 IOSF MBI access for Bay Trail, and CQE-independent SDHCI operation.
- Integration role: Converts ACPI-described SDHCI devices into configured `sdhci_host` instances, layering in slot quirks/caps, GPIO card-detect, runtime PM, and sleep/resume handling. It is the policy layer above standard `sdhci` mechanics.
- Risks: Behavior is table-driven and split across ACPI HID/UID, DMI quirks, and vendor callbacks; missing or wrong table entries can silently misconfigure card-detect polarity, power sequencing, or supported modes. `sdhci_acpi_probe()` assumes `slot` may be absent and handles that, so capability defaults matter.
- Study notes: Intel flow is the richest path: DSM capability discovery narrows advertised UHS modes after probe. AMD path is notable because tuned-clock state survives across mode changes only through custom bookkeeping, not generic SDHCI behavior.
