# Research: sources/bpf-next/include/dt-bindings/pwm/pwm.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/pwm/pwm.h`
Purpose: Generic PWM binding flags. Important symbols: `PWM_POLARITY_INVERTED`. Dependencies: none. Integration: DTS PWM specifiers append this flag in the standard flags cell. Risks/study: intentionally tiny shared ABI; many bindings assume this exact bit layout.
