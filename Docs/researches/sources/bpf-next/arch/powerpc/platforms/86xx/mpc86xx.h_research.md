# Research: sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx.h

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/86xx/mpc86xx.h`
- Purpose/role: common declarations for 86xx PIC/SMP/time/device-publish helpers.
- Key symbols/deps: `mpc86xx_smp_init()`, `mpc86xx_init_irq()`, `mpc86xx_time_init()`, `mpc86xx_common_publish_devices()`.
- Risks/study notes: purely interface-level, but central to keeping the board files thin.
