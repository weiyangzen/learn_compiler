# Research: sources/bpf-next/drivers/acpi/x86/cmos_rtc.c

Source group: `group-001037-43761e4993bf`
Grouped report: `Docs/researches/groups/group-001037-43761e4993bf_research.md`

## `sources/bpf-next/drivers/acpi/x86/cmos_rtc.c`
Purpose: Installs ACPI CMOS address-space support and optionally creates platform devices for ACPI RTC/TAD nodes.

Important symbols/configuration: `acpi_cmos_rtc_ids[]` matches `ACPI000E` and `ACPI_CMOS_RTC_IDS`. `acpi_cmos_rtc_space_handler()` implements `ACPI_ADR_SPACE_CMOS` reads/writes using `CMOS_READ/WRITE` under `rtc_lock`. `acpi_install_cmos_rtc_space_handler()` installs the handler once. `acpi_cmos_rtc_attach()` installs the handler and creates a platform device; it sets global `cmos_rtc_platform_device_present` when the matched ID’s `driver_data` is zero. `acpi_cmos_rtc_init()` registers the scan handler.

Dependencies: ACPI scan/operation regions, RTC spinlock and CMOS I/O helpers, ACPI platform-device creation.

Integration role: Enables AML accessing CMOS space through a kernel handler and exposes matched ACPI RTC/TAD devices as platform devices for drivers.

Risks: The handler treats `value64` as a byte buffer and writes `DIV_ROUND_UP(bits, 8)` bytes without separately validating access size beyond address range. Handler install is global and first-match wins.

Study notes: `acpi_create_platform_device()` failure is logged but not fatal to namespace scan; the space handler is the more important side effect.
