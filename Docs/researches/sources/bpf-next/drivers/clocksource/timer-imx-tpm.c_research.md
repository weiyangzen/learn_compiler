# Research: sources/bpf-next/drivers/clocksource/timer-imx-tpm.c

Source group: `group-001198-302d1c4350a1`
Grouped report: `Docs/researches/groups/group-001198-302d1c4350a1_research.md`

## `sources/bpf-next/drivers/clocksource/timer-imx-tpm.c`
Implements the i.MX TPM block as both clockevent and clocksource using the `timer_of` helper. Important pieces are TPM register definitions, `counter_width`, `tpm_set_next_event()` with an `-ETIME` safety check, `tpm_clockevent_init()`, and `tpm_clocksource_init()`; it depends on DT clocks, `timer-of.h`, `clocksource_mmio_init()`, and optional ARM delay/sched_clock registration. Integration role: one TPM channel runs free-running for clocksource while channel 0 compare interrupt provides one-shot events, with divisor choice based on 16-bit vs 32-bit hardware. Risks/study notes: several globals (`timer_base`, `counter_width`) make this singleton-only; clocksource/event rates are derived by `>> 3`, so prescaler assumptions matter; and the min-delta miss workaround is explicitly based on observed bus contention.
