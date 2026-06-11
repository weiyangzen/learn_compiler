# Research: sources/bpf-next/drivers/pwm/pwm-atmel-tcb.c

Source group: `group-003115-9a2a0dee5d19`
Grouped report: `Docs/researches/groups/group-003115-9a2a0dee5d19_research.md`

## `sources/bpf-next/drivers/pwm/pwm-atmel-tcb.c`
- Purpose: PWM driver built on Atmel Timer Counter Blocks, exposing two PWM outputs that share a timer channel and therefore must share period/divider constraints.
- Important symbols: per-output cached config in `struct atmel_tcb_pwm_device`; request path reads existing TC register state; `atmel_tcb_pwm_config()` chooses divisors and enforces same-period coupling across the paired PWM group; `chip->atomic = true`.
- Dependencies/integration: syscon regmap to parent TCB registers, parent clocks (`tX_clk`, `slow_clk`, optional `gclk`), OF match data giving counter width/gclk capability, suspend/resume register backup.
- Risks: paired outputs cannot independently choose period/divider; many paths directly manipulate shared TC channel state under a spinlock; hardware semantics around duty 0/full and polarity are special-cased in software-trigger behavior.
- Study notes: this is a good example of a backend whose constraints are cross-channel, not just per-PWM.
