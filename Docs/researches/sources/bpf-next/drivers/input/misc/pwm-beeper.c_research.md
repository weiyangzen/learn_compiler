# Research: sources/bpf-next/drivers/input/misc/pwm-beeper.c

Source group: `group-002024-e0afc5f2fded`
Grouped report: `Docs/researches/groups/group-002024-e0afc5f2fded_research.md`

## `sources/bpf-next/drivers/input/misc/pwm-beeper.c`
Generic PWM-backed beeper that registers an `EV_SND` device handling `SND_BELL` and `SND_TONE`. Key symbols are `struct pwm_beeper`, `pwm_beeper_event()`, worker `pwm_beeper_work()`, and amplifier sequencing in `pwm_beeper_on()` / `pwm_beeper_off()` using an optional regulator named `"amp"`. It depends on the PWM framework, regulator framework, input core, and a device property `beeper-hz` with a 1 kHz default. Integration role is simple host-bus beeper output; study the suspend logic carefully because it relies on `input->event_lock` to prevent work resubmission races rather than protecting `period` directly.
