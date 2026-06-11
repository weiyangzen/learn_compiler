# Research: sources/bpf-next/drivers/pwm/pwm-fsl-ftm.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-fsl-ftm.c`
- Purpose: Freescale/NXP FlexTimer Module PWM driver using `regmap` and the generic PWM core; supports SoC variants with shared period across channels.
- Important symbols/config: `struct fsl_ftm_soc` describes quirks (`has_enable_bits`, `has_flt_reg`, `npwm`); `struct fsl_pwm_periodcfg` caches the chosen clock source/prescaler/MOD; `fsl_pwm_apply_config()` enforces one hardware period for all active channels; DT matches `fsl,vf610-ftm-pwm`, `fsl,imx8qm-ftm-pwm`, `nxp,s32g2-ftm-pwm`.
- Dependencies/integration: depends on `linux/fsl/ftm.h` register definitions, four clocks (`ftm_sys`, `ftm_fix`, `ftm_ext`, `ftm_cnt_clk_en`, optional `ipg`), `regcache` for suspend/resume, and the platform PWM framework.
- Risks/study notes: period changes are blocked with `-EBUSY` if other PWMs are active; write protection handling around FTM registers is central; suspend code disables clocks per requested/enabled PWM and assumes cached register restore is sufficient.
