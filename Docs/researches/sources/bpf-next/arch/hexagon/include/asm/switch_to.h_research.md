# Research: sources/bpf-next/arch/hexagon/include/asm/switch_to.h

Source group: `group-000746-36e9ff6062fc`
Grouped report: `Docs/researches/groups/group-000746-36e9ff6062fc_research.md`

## `sources/bpf-next/arch/hexagon/include/asm/switch_to.h`
Purpose: context-switch API declaration. Key items: declares `__switch_to(prev,next,last)` and wraps it with `switch_to(p,n,r)`. Dependencies/integration: implemented in `kernel/vm_switch.S`, used by scheduler core. Risks/study: wrapper preserves Linux’s expected `switch_to` calling convention.
