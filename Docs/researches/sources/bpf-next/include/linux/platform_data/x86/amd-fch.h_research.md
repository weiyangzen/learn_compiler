# Research: sources/bpf-next/include/linux/platform_data/x86/amd-fch.h

Source group: `group-003801-0ac0f18c240f`
Grouped report: `Docs/researches/groups/group-003801-0ac0f18c240f_research.md`

## `sources/bpf-next/include/linux/platform_data/x86/amd-fch.h`
Purpose: AMD FCH PM-base/register-offset constants. Key symbols: `FCH_PM_BASE`, `FCH_PM_DECODEEN`, `FCH_PM_DECODEEN_SMBUS0SEL`, scratch and reset-status offsets. Integration role is a shared low-level register map for x86 AMD platform code. Risks/study: pure constants, but these are hardware ABI values.
