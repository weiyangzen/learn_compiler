# Research: sources/bpf-next/drivers/media/rc/pwm-ir-tx.c

Source group: `group-002233-ed6df311584e`
Grouped report: `Docs/researches/groups/group-002233-ed6df311584e_research.md`

## `sources/bpf-next/drivers/media/rc/pwm-ir-tx.c`
- Purpose: raw IR transmit-only `rc-core` driver that turns a Linux PWM device into an IR blaster.
- Important symbols: `struct pwm_ir` stores PWM handle, hrtimer/completion state, carrier/duty-cycle settings, and transmit buffer cursor; OF matches are `"pwm-ir-tx"` and `"nokia,n900-ir"`.
- TX paths: `pwm_ir_tx_sleep()` uses `pwm_apply_might_sleep()` plus `usleep_range()` for sleepable PWM providers; `pwm_ir_tx_atomic()` uses an `hrtimer` and `pwm_apply_atomic()` for tighter timing; `pwm_ir_timer()` advances pulse/space edges and catches up after latency spikes.
- Integration role: `pwm_ir_probe()` allocates `RC_DRIVER_IR_RAW_TX`, wires `tx_ir`, `s_tx_duty_cycle`, and `s_tx_carrier`, and chooses the atomic vs sleepable path based on `pwm_might_sleep()`.
- Dependencies: PWM framework, high-resolution timers, completion API, device tree matching, and `rc-core` raw TX callbacks.
- Risks: the atomic path stores `pwm_ir->state = &state` where `state` is a stack object in `pwm_ir_tx_atomic()`; correctness depends on the hrtimer/completion finishing before the function returns. Timing accuracy also degrades intentionally on sleeping PWM devices.
