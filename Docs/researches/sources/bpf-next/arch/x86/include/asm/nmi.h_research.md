# Research: sources/bpf-next/arch/x86/include/asm/nmi.h

Source group: `group-000915-8e9755588170`
Grouped report: `Docs/researches/groups/group-000915-8e9755588170_research.md`

## `sources/bpf-next/arch/x86/include/asm/nmi.h`
- Purpose: NMI handler registration and policy interface.
- Key symbols/config: panic controls (`unknown_nmi_panic`, etc.), NMI type enum, `NMI_DONE` / `NMI_HANDLED`, `struct nmiaction`, `register_nmi_handler`, `unregister_nmi_handler`, emergency handler setter, `stop_nmi/restart_nmi/local_touch_nmi`.
- Dependencies/integration: used by x86 NMI dispatchers, perf/local APIC code, and platform-specific NMI handlers.
- Risks: ordering via `NMI_FLAG_FIRST` matters; handler naming is used as unregister key; emergency handler path implies special recovery semantics.
- Study notes: the comments around unknown NMIs explain why multiple handler categories exist.
