# Research: sources/bpf-next/drivers/pwm/pwm-sti.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-sti.c`
- Purpose: STi PWM/capture combo driver using regmap/regmap-fields, supporting PWM outputs and input capture in one block.
- Key pieces: `sti_pwm_get_prescale()` only accepts exact period matches among the discrete prescaler choices; `configured` bitmap plus `cur` enforce shared-period restrictions; capture side uses `sti_cpt_ddata` snapshots, waitqueues, and interrupt-driven edge sequencing.
- Behavior/integration: `apply()` validates the channel against `pwm_num_devs`, configures duty by writing `PWM_OUT_VAL(x)`, and uses a common output-enable bit with `en_count`; `capture()` arms edge selection, waits for IRQ-collected timestamps, then derives period/duty from three edges.
- Risks/study notes: period sharing across configured outputs is strict and can reject otherwise plausible requests; IRQ handler flips capture edge mode dynamically, so capture correctness depends on that small state machine.
