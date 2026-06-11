# Research: sources/bpf-next/drivers/rtc/rtc-ps3.c

Source group: `group-003147-7365bf9c4ab5`
Grouped report: `Docs/researches/groups/group-003147-7365bf9c4ab5_research.md`

## `sources/bpf-next/drivers/rtc/rtc-ps3.c`
- Purpose: PS3 platform RTC shim that reads a hypervisor RTC value and applies an OS-maintained offset.
- Important symbols/config: `read_rtc()` calls `lv1_get_rtc()`, while `ps3_os_area_get_rtc_diff()` / `ps3_os_area_set_rtc_diff()` provide the mutable Unix-time delta.
- Dependencies: PS3 platform support, LV1 hypervisor calls, RTC core.
- Integration role: the driver does not touch hardware registers directly; it registers a simple RTC where reads are `hypervisor_rtc + saved_diff` and writes update only the saved diff.
- Risks: `read_rtc()` uses `BUG_ON(result)`, so a failed hypervisor call is fatal rather than recoverable. No alarm or wake integration exists.
- Study notes: this is conceptually closer to a virtualization-time adapter than a traditional RTC chip driver.
