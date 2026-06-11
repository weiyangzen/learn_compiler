# Research: sources/bpf-next/drivers/acpi/acpica/hwsleep.c

Source group: `group-001025-d35f2e78bb87`
Grouped report: `Docs/researches/groups/group-001025-d35f2e78bb87_research.md`

## `sources/bpf-next/drivers/acpi/acpica/hwsleep.c`
- Purpose: legacy ACPI sleep/wake path using FADT PM1 registers when `!ACPI_REDUCED_HARDWARE`.
- Important symbols: `acpi_hw_legacy_sleep`, `acpi_hw_legacy_wake_prep`, `acpi_hw_legacy_wake`; globals `acpi_gbl_sleep_type_a/b`, `acpi_gbl_sleep_type_a_s0/b_s0`, `acpi_gbl_system_awake_and_running`.
- Dependencies: bit-register metadata via `acpi_hw_get_bit_register_info`; PM register access via `acpi_hw_register_read`, `acpi_hw_write_pm1_control`, `acpi_read_bit_register`, `acpi_write_bit_register`; GPE helpers; AML sleep methods via `acpi_hw_execute_sleep_method`; OS hooks `acpi_os_enter_sleep`, `acpi_os_stall`.
- Integration role: implements the non-reduced-hardware backend selected by higher-level sleep APIs; coordinates PM1 programming, GPE masking, wake-status clearing, and `_WAK/_SST`.
- Risks: hard requirement on interrupt state is only documented, not enforced; global sleep-type state is shared across phases; S4/S5 retry logic depends on long stall and write-only `SLP_EN`; wake wait is open-ended polling on `WAKE_STATUS`.
- Study notes: the code intentionally splits `SLP_TYP` and `SLP_EN` writes for hardware quirks; wake prep forces S0 sleep type on some machines; post-wake re-enables runtime GPEs before invoking `_WAK`.
