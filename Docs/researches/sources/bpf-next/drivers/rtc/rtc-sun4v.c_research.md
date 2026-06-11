# Research: sources/bpf-next/drivers/rtc/rtc-sun4v.c

Source group: `group-003149-fc224202e5a8`
Grouped report: `Docs/researches/groups/group-003149-fc224202e5a8_research.md`

## `sources/bpf-next/drivers/rtc/rtc-sun4v.c`
- Purpose/integration: built-in SUN4V hypervisor RTC exposing host TOD read/write services to Linux.
- Key symbols/deps: `hypervisor_get_time()` and `hypervisor_set_time()` retry on `HV_EWOULDBLOCK` with bounded `udelay()` loops and map other failures to warnings/errors; RTC ops are only time read/set.
- Risks/study notes: behavior is entirely hypervisor-mediated, with no alarm or local state; on timeout or unsupported operations the driver degrades to warning plus zero/negative error returns.
