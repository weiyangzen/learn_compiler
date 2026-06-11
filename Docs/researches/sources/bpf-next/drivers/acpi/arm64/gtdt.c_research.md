# Research: sources/bpf-next/drivers/acpi/arm64/gtdt.c

Source group: `group-001030-cec6f67874fc`
Grouped report: `Docs/researches/groups/group-001030-cec6f67874fc_research.md`

## `sources/bpf-next/drivers/acpi/arm64/gtdt.c`
- Purpose: ARM64 GTDT parser used both for architectural timer setup helpers and later platform-device creation for SBSA watchdogs and MMIO timers.
- Important symbols/configuration: descriptor `acpi_gtdt_desc`, iterators `platform_timer_valid()` / `for_each_platform_timer`, helpers `acpi_gtdt_map_ppi()`, `acpi_gtdt_c3stop()`, `acpi_gtdt_init()`, `gtdt_parse_timer_block()`, `gtdt_import_sbsa_gwdt()`, `gtdt_platform_timer_init()`.
- Dependencies: ACPI GTDT table structures, GSI registration, arch timer structures, platform-device APIs.
- Integration role: caches GTDT layout for early timer code, later reacquires a permanent mapping to enumerate platform timers, registering `"sbsa-gwdt"` and `"gtdt-arm-mmio-timer"` devices.
- Risks: parser contains substantial firmware-shape validation; malformed frame counts, duplicate frame numbers, or invalid IRQ mapping abort a timer block and unwind registered GSIs.
- Study notes: the comment around `gtdt_platform_timer_init()` is important: early ACPI table mappings may be temporary, so GTDT parsing is reinitialized before late platform-device enumeration.
