# Research: sources/bpf-next/drivers/rtc/rtc-efi.c

Source group: `group-003144-d005dabcba3f`
Grouped report: `Docs/researches/groups/group-003144-d005dabcba3f_research.md`

## `sources/bpf-next/drivers/rtc/rtc-efi.c`
Purpose: RTC class wrapper around EFI runtime `get_time`/`set_time`. Important symbols: EFI-to-`rtc_time` converters, custom `compute_yday()`/`compute_wday()`, `efi_procfs()` exposing raw EFI capabilities, and probe-time availability test via `efi.get_time()`. Dependencies/integration: EFI runtime services, RTC core, procfs hook, platform driver registration. Risks/study notes: no alarms; `set_time()` always writes `EFI_UNSPECIFIED_TIMEZONE`; daylight handling is translated but not persisted with timezone semantics.
