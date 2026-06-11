# Research: sources/bpf-next/drivers/pwm/pwm-lp3943.c

Source group: `group-003116-2e40a244382a`
Grouped report: `Docs/researches/groups/group-003116-2e40a244382a_research.md`

## `sources/bpf-next/drivers/pwm/pwm-lp3943.c`
- Purpose: PWM front-end for the LP3943 LED/GPIO expander, mapping each of two hardware PWM generators onto configured output sets.
- Important symbols/config: `lp3943_pwm_request_map()` claims output pins via `pin_used`; `lp3943_pwm_config()` clamps period to the chip’s discrete 6.25 µs..1.6 ms range and scales duty to 8-bit; DT parser reads `ti,pwm0` / `ti,pwm1` output lists.
- Dependencies/integration: tightly coupled to parent `struct lp3943`, platform data or DT-provided output maps, and mux register helpers from the MFD.
- Risks/study notes: output ownership is the main correctness constraint; disabling sets outputs high because pins are open-drain, which matters for consumers expecting inactive-low semantics.
