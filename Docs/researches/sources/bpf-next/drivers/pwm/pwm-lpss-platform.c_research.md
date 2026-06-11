# Research: sources/bpf-next/drivers/pwm/pwm-lpss-platform.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lpss-platform.c`
- Purpose: ACPI/platform transport wrapper for Intel LPSS PWM.
- Important symbols/config: `pwm_lpss_probe_platform()` gets `pwm_lpss_boardinfo` from ACPI match data, maps MMIO, delegates to `devm_pwm_lpss_probe()`, and conditionally sets `DPM_FLAG_NO_DIRECT_COMPLETE | DPM_FLAG_SMART_SUSPEND`.
- Dependencies/integration: shared with `pwm-lpss.c`; ACPI IDs map to BayTrail/Braswell/Broxton-style board descriptions.
- Risks/study notes: the direct-complete suppression for Cherry Trail/Braswell is important because AML may touch PWM registers behind Linux’s back.
