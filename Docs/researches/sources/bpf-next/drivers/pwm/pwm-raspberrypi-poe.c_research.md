# Research: sources/bpf-next/drivers/pwm/pwm-raspberrypi-poe.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-raspberrypi-poe.c`
- Purpose: exposes Raspberry Pi PoE HAT fan PWM as a Linux `pwm_chip`, but the real control path is Raspberry Pi firmware mailboxes rather than MMIO.
- Key pieces: `struct raspberrypi_pwm` caches `firmware` and last 8-bit `duty_cycle`; `raspberrypi_pwm_{set,get}_property()` marshal `struct raspberrypi_pwm_prop` over `rpi_firmware_property()` using `RPI_FIRMWARE_{SET,GET}_POE_HAT_VAL`; fixed limits are `RPI_PWM_MAX_DUTY=255` and `RPI_PWM_PERIOD_NS=80000`.
- Behavior/integration: `apply()` rejects periods shorter than 80 us and any inverted polarity, maps disabled to duty 0, writes only `RPI_PWM_CUR_DUTY_REG`, and `probe()` obtains the parent firmware node plus initial duty before `devm_pwmchip_add()`.
- Risks/study notes: hardware has no true disable, no polarity support, and fixed frequency; state is partly software-cached, so correctness depends on firmware not changing duty behind the driver.
