# Research: sources/bpf-next/drivers/pwm/pwm-vt8500.c

Source group: `group-003118-c44f191772e2`
Grouped report: `Docs/researches/groups/group-003118-c44f191772e2_research.md`

## `sources/bpf-next/drivers/pwm/pwm-vt8500.c`
- Purpose: Linux PWM driver for VIA/Wondermedia VT8500-class hardware; exposes 2 implemented channels even though the register block reserves space for 4.
- Important symbols: register macros `REG_CTRL/SCALAR/PERIOD/DUTY/STATUS`, control bits like `CTRL_ENABLE`, `CTRL_INVERT`, `CTRL_AUTOLOAD`, and status bits used by `vt8500_pwm_busy_wait()`.
- Dependencies/integration: platform driver bound by `compatible = "via,vt8500-pwm"`, uses `devm_pwmchip_alloc/add`, MMIO resource mapping, and a prepared clock from the common clock framework.
- Risks/study notes: `->apply()` always reconfigures period/duty before enabling because cached PWM state may not match hardware; clock lifetime is asymmetric (`enable` leaves clock on until `disable`), and status polling is a busy wait with only a warning on timeout.
