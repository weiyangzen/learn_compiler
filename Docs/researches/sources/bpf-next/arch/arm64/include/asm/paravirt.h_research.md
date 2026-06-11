# Research: sources/bpf-next/arch/arm64/include/asm/paravirt.h

Source group: `group-000728-3f88e9b1bc09`
Grouped report: `Docs/researches/groups/group-000728-3f88e9b1bc09_research.md`

## `sources/bpf-next/arch/arm64/include/asm/paravirt.h`
- Purpose: tiny arm64 paravirt hook declaration.
- Key symbols/config: declares `pv_time_init()` under `CONFIG_PARAVIRT`, otherwise a no-op macro.
- Integration/risk/study: simple build-time feature hook.
