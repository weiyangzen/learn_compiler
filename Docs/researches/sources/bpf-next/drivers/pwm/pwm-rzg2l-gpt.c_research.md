# Research: sources/bpf-next/drivers/pwm/pwm-rzg2l-gpt.c

Source group: `group-003117-610987204858`
Grouped report: `Docs/researches/groups/group-003117-610987204858_research.md`

## `sources/bpf-next/drivers/pwm/pwm-rzg2l-gpt.c`
- Purpose: newer Renesas RZ/G2L GPT PWM driver exposing 16 logical outputs over 8 hardware channels, with two IOs sharing one counter per hardware channel.
- Key pieces: channel math macros `RZG2L_GET_CH()` and `rzg2l_gpt_subchannel()`; per-channel arrays `period_ticks`, `channel_request_count`, `channel_enable_count`; `rzg2l_gpt_config()` programs `GTCR`, `GTUDDTYC`, `GTPR`, `GTCCR`, `GTCNT`, `GTBER`.
- Behavior/integration: `request/free` only count logical users; `apply()` is serialized with `guard(mutex)`, rejects inverted polarity, enforces shared-period rules when sibling outputs are active, and enables/disables output bits in `GTIOR` separately from starting/stopping the counter.
- Risks/study notes: disabling one logical output can stop the shared counter if it was the last enabled user; period-sharing policy is explicit and currently conservative, so multi-output use can return `-EBUSY`.
