# Research: sources/bpf-next/arch/powerpc/platforms/pseries/ras.c

Source group: `group-000851-ee88c56dfae8`
Grouped report: `Docs/researches/groups/group-000851-ee88c56dfae8_research.md`

## `sources/bpf-next/arch/powerpc/platforms/pseries/ras.c`
- Purpose: implements pSeries RAS interrupt handling for hotplug, EPOW/power events, internal hardware errors, and firmware-assisted machine-check decoding/recovery.
- Key symbols/config: IRQ init binds `/event-sources/*` nodes to handlers; hotplug interrupts feed `queue_hotplug_event()`, EPOW interrupts parse RTAS logs into shutdown/warning actions, and error interrupts can power off immediately on fatal severity. Machine-check flow is split between firmware-NMI buffer extraction (`fwnmi_get_errinfo()`), real-mode triage, and virtual-mode translation into `machine_check_event` / `mce_error_info`.
- Dependencies/integration/risk: depends heavily on RTAS log formats, FWNMI support, `local_paca` buffers, `mce.h`, and orderly/emergency poweroff paths. Study notes: error-log parsing is version/section-format sensitive; real-mode handling tries limited recovery for ERAT/SLB cases; and buffer lifetime is delicate because per-CPU MCE storage is intentionally lockless.
