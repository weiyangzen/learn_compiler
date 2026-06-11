# Research: sources/bpf-next/arch/arm/mach-pxa/regs-rtc.h

Source group: `group-000708-4f50ce700e7f`
Grouped report: `Docs/researches/groups/group-000708-4f50ce700e7f_research.md`

## `sources/bpf-next/arch/arm/mach-pxa/regs-rtc.h`
Purpose: RTC register and bit definitions for PXA. Key symbols/config: `RCNR`, `RTAR`, `RTSR`, `RTTR`, `PIAR`, and interrupt/alarm bits like `RTSR_ALE`, `RTSR_HZE`, `RTSR_AL`. Dependencies/integration: consumed by RTC drivers or board code needing direct RTC control. Risks/study notes: no behavior here, just the hardware contract.
