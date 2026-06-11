# Research: sources/bpf-next/drivers/acpi/acpica/hwxfsleep.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwxfsleep.c`
- Purpose: exported sleep/wake orchestration layer, plus FACS waking-vector programming and S4 BIOS sleep entry.
- Important symbols: static `acpi_hw_set_firmware_waking_vector`, `acpi_set_firmware_waking_vector`, `acpi_enter_sleep_state_s4bios`, `acpi_enter_sleep_state_prep`, `acpi_enter_sleep_state`, `acpi_leave_sleep_state_prep`, `acpi_leave_sleep_state`.
- Important configuration: legacy-vs-extended backend chosen by `acpi_gbl_reduced_hardware`; `acpi_enter_sleep_state_s4bios` omitted under reduced hardware.
- Dependencies: FACS global `acpi_gbl_FACS`; FADT fields such as `smi_command` and `s4_bios_request`; sleep-type API; AML methods `_PTS`, `_SST`; backend calls into `acpi_hw_legacy_*` or `acpi_hw_extended_*`.
- Integration role: high-level exported suspend/resume path above the concrete hardware backend.
- Risks: waking-vector logic intentionally prefers 32-bit vector semantics due to known resume failures with 64-bit vector use; prep path caches S0 and target sleep types in globals; interrupt-state requirements are contractual.
- Study notes: `_SST` value selection is state-specific; `acpi_enter_sleep_state` validates `SLP_TYP` range before dispatch; S4 BIOS path polls wake status after issuing the SMI command.
