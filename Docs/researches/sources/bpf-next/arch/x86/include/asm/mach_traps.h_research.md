# Research: sources/bpf-next/arch/x86/include/asm/mach_traps.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/mach_traps.h`
- Purpose: generic machine-specific NMI helper routines.
- Key symbols/config: NMI reason port/masks, `default_get_nmi_reason()`, `reassert_nmi()`.
- Dependencies/integration: relies on CMOS locking from `mc146818rtc.h` and direct access to RTC ports `0x70/0x71`.
- Risks: NMI/CMOS interactions are delicate; `reassert_nmi()` preserves/restores CMOS index ownership to avoid corrupting concurrent RTC access.
- Study notes: useful context for legacy NMI source handling and why CMOS access needs special NMI-safe locking.
