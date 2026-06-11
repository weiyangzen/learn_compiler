# Research: sources/bpf-next/include/linux/platform_data/x86/intel-mid_wdt.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/intel-mid_wdt.h`
Purpose: Intel MID watchdog platform data. Key symbols: `struct intel_mid_wdt_pdata { irq, probe }`. Depends on `platform_device.h`; integration role is supplying an IRQ and platform-specific extra probe step. Risks/study: callback naming suggests layered probing; no remove hook is exposed.
