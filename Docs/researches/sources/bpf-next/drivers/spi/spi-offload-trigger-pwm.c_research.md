# Research: sources/bpf-next/drivers/spi/spi-offload-trigger-pwm.c

Source group: `group-003307-7df4d193bf6a`
Grouped report: `Docs/researches/groups/group-003307-7df4d193bf6a_research.md`

## `sources/bpf-next/drivers/spi/spi-offload-trigger-pwm.c`
- Purpose: generic periodic SPI offload trigger implemented with a PWM waveform.
- Important symbols/config: private state `struct spi_offload_trigger_pwm_state`, match type `SPI_OFFLOAD_TRIGGER_PERIODIC`, `validate()` using `pwm_round_waveform_might_sleep()`, `enable()` using `pwm_set_waveform_might_sleep()`, and `disable()` by forcing duty cycle to zero.
- Dependencies/integration: hooks into the SPI offload trigger framework and Linux PWM subsystem. Probe gets a PWM, enables it with zero duty, then registers the trigger against the device fwnode.
- Risks: disable does not turn the PWM off, it keeps the PWM enabled with `duty_length_ns = 0`; that is intentional for “trigger off” semantics but matters for power/debug expectations. Current implementation fixes duty cycle at 50%, so only frequency/offset are variable.
- Study notes: `validate()` mutates requested config to hardware-rounded values, so consumers should re-check the resulting `frequency_hz` and `offset_ns`.
