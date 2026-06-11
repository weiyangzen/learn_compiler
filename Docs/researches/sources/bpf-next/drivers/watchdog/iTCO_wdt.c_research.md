# Research: sources/bpf-next/drivers/watchdog/iTCO_wdt.c

Source group: `group-003513-9ddff3a593c5`
Grouped report: `Docs/researches/groups/group-003513-9ddff3a593c5_research.md`

## `sources/bpf-next/drivers/watchdog/iTCO_wdt.c`
- Purpose: Intel TCO watchdog platform driver covering multiple ICH/PCH generations, including NO_REBOOT bit management, I/O-resource TCO programming, and suspend-to-idle handling.
- Key symbols/config: `struct iTCO_wdt_private`, module params `heartbeat`, `nowayout`, `turn_SMI_watchdog_clear_off`; version-aware helpers `seconds_to_ticks()` / `ticks_to_seconds()`, multiple `update_no_reboot_bit_*()` implementations, and `iTCO_wdt_no_reboot_bit_setup()`.
- Dependencies/integration: relies on platform data from chipset glue (`itco_wdt_platform_data`), TCO/SMI I/O resources, and sometimes MMIO GCS/PMC or Intel PMC APIs; registers a watchdog core device and preserves running-state detection from `TCO1_CNT`.
- Risks/study notes: hardware semantics vary materially by TCO version, especially timeout units and NO_REBOOT storage; probe force-clears status bits and may disable SMI-based watchdog clearing; suspend only stops watchdog for suspend-to-idle style cases, reflecting ACPI-specific timekeeping constraints.
