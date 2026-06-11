# Research: sources/bpf-next/drivers/net/fddi/skfp/h/skfbiinc.h

Source group: `group-002678-603c0eb6bab1`
Grouped report: `Docs/researches/groups/group-002678-603c0eb6bab1_research.md`

## `sources/bpf-next/drivers/net/fddi/skfp/h/skfbiinc.h`
- Purpose/integration: supplemental hardware/include glue, especially interrupt-mask presets and assembly-friendly aliases.
- Important symbols/deps: `IMASK_FAST` and `ISR_MASK` define the default board interrupt mask used in `drvfbi.c`; numerous `FMA_*` aliases flatten register-address macros for assembly or shared low-level code; `DRV_PCM_STATE_CHANGE` and `DRV_RMT_INDICATION` default to no-ops.
- Risks/study notes: interrupt coverage is partly encoded here rather than in C logic, so changing masks affects global ISR behavior; the default driver hooks are intentionally weak and may be overridden by platform code.
