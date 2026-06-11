# Research: sources/bpf-next/arch/powerpc/platforms/8xx/m8xx_setup.c

Source group: `group-000842-7e2d5300d8f4`
Grouped report: `Docs/researches/groups/group-000842-7e2d5300d8f4_research.md`

## `sources/bpf-next/arch/powerpc/platforms/8xx/m8xx_setup.c`
- Purpose/role: core 8xx timer/RTC/restart support, including decrementer calibration from DT frequencies and keep-alive register unlock sequences.
- Key symbols/deps: `mpc8xx_calibrate_decr()`, `get_freq()`, `mpc8xx_set_rtc_time()`, `mpc8xx_get_rtc_time()`, `mpc8xx_restart()`, IMMR SIT/clock-reset registers.
- Risks/study notes: this is the main non-board-specific runtime setup for 8xx; it assumes intimate knowledge of keep-alive lock semantics and timer interrupt wiring.
