# Research: sources/bpf-next/arch/x86/include/asm/suspend.h

Source group: `group-000917-9fcdd6575a3e`
Grouped report: `Docs/researches/groups/group-000917-9fcdd6575a3e_research.md`

## `sources/bpf-next/arch/x86/include/asm/suspend.h`
- Common suspend/hibernate include that selects 32-/64-bit saved-context definitions and exposes low-level restore symbols and `restore_image()`.
- Integration is hibernation/suspend assembly handoff. Risk: several symbols are `__visible` assembly interfaces, so naming/layout stability matters.
