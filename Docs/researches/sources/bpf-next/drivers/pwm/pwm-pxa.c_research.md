# Research: sources/bpf-next/drivers/pwm/pwm-pxa.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-pxa.c`
- Purpose: PXA PWM driver for PXA25x/27x/168/910 with optional second channel on some platform IDs.
- Important symbols/config: `pxa_pwm_config()` derives `prescale`, `PV`, and `DC`, using `PWMDCR_FD` for 100% duty; OF bindings intentionally expose one device per channel and force single-channel semantics regardless of legacy multi-channel platform IDs.
- Dependencies/integration: MMIO + one clock + optional reset control; uses `of_pwm_single_xlate` for DT consumers.
- Risks/study notes: only normal polarity is supported; enable/disable is implemented indirectly through clock lifetime and zero-duty programming, so it is worth checking carefully when reasoning about actual inactive behavior.
