# Research: sources/bpf-next/drivers/pwm/pwm-renesas-tpu.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-renesas-tpu.c`
- Purpose: multi-channel Renesas TPU PWM driver that models up to four TPU channels and handles 0%/100% duty by switching pin state instead of running the timer.
- Key pieces: `struct tpu_pwm_device` tracks per-channel `polarity`, `prescaler`, `period`, `duty`, `timer_on`; `tpu_pwm_set_pin()` maps logical inactive/PWM/active states onto `TIOR`; `tpu_pwm_timer_start()` fully reprograms TCR/TMDR/TGRA/TGRB and starts via shared `TPU_TSTR`.
- Behavior/integration: `request()` initializes channel-local state, `apply()` handles polarity changes by disabling first, `tpu_pwm_config()` computes a 2-bit prescaler bucket and uses a fast path that updates only `TGRA` if period/prescaler are unchanged.
- Risks/study notes: clock/runtime-PM error paths are delicate because `tpu_pwm_timer_start()` calls `pm_runtime_get_sync()` but does not check its return; shared start register uses a spinlock, which is important because channels share `TPU_TSTR`.
