# Research: sources/bpf-next/drivers/pwm/pwm-lpss.h

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpss.h`
- Purpose: tiny shared header for the Intel LPSS PWM family.
- Important symbols/config: defines `struct pwm_lpss_chip`, `LPSS_MAX_PWMS`, and extern declarations for boardinfo tables exported by `pwm-lpss.c`.
- Dependencies/integration: bridges transport drivers and the shared core through `struct pwm_lpss_boardinfo` from `<linux/platform_data/x86/pwm-lpss.h>`.
- Risks/study notes: no behavior here; it is only the ABI surface tying the split implementation together.
