# Research: sources/bpf-next/drivers/pwm/pwm-imx1.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-imx1.c`
- Purpose: minimal i.MX1/i.MX21 PWM driver that mostly adjusts duty ratio against a preconfigured hardware period.
- Important symbols/config: only `MX1_PWMC`, `MX1_PWMS`, `MX1_PWMP` are used; `pwm_imx1_config()` reads the current period register and writes sample value `max - p`; only normal polarity is supported.
- Dependencies/integration: requires `ipg` and `per` clocks plus one MMIO resource; registers are touched only while clocks are enabled.
- Risks/study notes: period programming is intentionally incomplete and relies on boot firmware having already configured the block; suitable mostly for backlight-like consumers, not precise waveform generation.
