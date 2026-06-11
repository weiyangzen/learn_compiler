# Research: sources/bpf-next/drivers/pwm/pwm-cros-ec.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-cros-ec.c`
- Purpose: host-side PWM proxy that exposes ChromeOS EC-controlled PWM channels/types through the kernel PWM API.
- Important symbols: EC command helpers `cros_ec_pwm_set_duty()`/`get_duty()` use `EC_CMD_PWM_SET_DUTY` and `EC_CMD_PWM_GET_DUTY`; `use_pwm_type` switches between generic channel indices and DT-specific semantic PWM types like keyboard/display backlight.
- Dependencies/integration: ChromeOS EC command transport, OF compatibility `google,cros-ec-pwm` or `google,cros-ec-pwm-type`, and `.apply`/`.get_state`; `cros_ec_num_pwms()` probes channel count by reading until EC returns invalid parameter.
- Risks: period is effectively fixed to `EC_PWM_MAX_DUTY`; EC merges “disabled” with zero duty, so the driver emulates enable as duty>0; supported channel count can be probe-time dynamic and error-code dependent.
- Study notes: the DT binding mismatch with normal PWM cells is handled manually by pre-populating `pwm->args.period`.
