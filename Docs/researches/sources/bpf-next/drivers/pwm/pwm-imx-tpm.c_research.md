# Research: sources/bpf-next/drivers/pwm/pwm-imx-tpm.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-imx-tpm.c`
- Purpose: i.MX TPM PWM driver for a timer block where period/counter are shared across channels.
- Important symbols/config: `pwm_imx_tpm_round_state()` computes prescaler, MOD, and CnV from requested state; `struct imx_tpm_pwm_chip` tracks `user_count`, `enable_count`, and `real_period`; channel enable/polarity come from `CnSC` `ELS/MSB/MSA` fields.
- Dependencies/integration: MMIO + one enabled clock + pinctrl sleep/default transitions; channel count is read dynamically from `PWM_IMX_TPM_PARAM`.
- Risks/study notes: shared-period restriction is enforced with `-EBUSY`; active polarity changes are refused; register update waits by polling until latched, so timeout/error behavior matters for debugging.
