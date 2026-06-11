# Research: sources/bpf-next/arch/powerpc/platforms/8xx/mpc8xx.h

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/mpc8xx.h`
- Purpose/role: shared prototypes for 8xx restart, timer, RTC, and IRQ helpers.
- Key symbols/deps: `mpc8xx_restart()`, `mpc8xx_calibrate_decr()`, `mpc8xx_set_rtc_time()`, `mpc8xx_get_rtc_time()`, `mpc8xx_get_irq()`.
- Risks/study notes: small interface header, central to board files.
