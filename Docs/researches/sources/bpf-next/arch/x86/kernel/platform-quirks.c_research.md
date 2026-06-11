# Research: sources/bpf-next/arch/x86/kernel/platform-quirks.c

Source group: `group-000931-b7b7fbdb50d4`
Grouped report: `Docs/researches/groups/group-000931-b7b7fbdb50d4_research.md`

## `sources/bpf-next/arch/x86/kernel/platform-quirks.c`
- Purpose: initializes generic legacy-platform feature flags based on `hardware_subarch`.
- Important symbols/config: `x86_early_init_platform_quirks()`, `x86_pnpbios_disabled()`, `arch_pnpbios_disabled()`, and fields under `x86_platform.legacy`.
- Dependencies/integration: consumes `boot_params.hdr.hardware_subarch`, updates global x86 platform policy before later device/resource setup, and optionally calls `x86_platform.set_legacy_features()`.
- Risks: global defaults here affect RTC, i8042, warm reset, BIOS region reservation, and PNPBIOS behavior system-wide.
- Study notes: this is policy selection, not probing; subarch decides whether legacy devices are assumed present.
