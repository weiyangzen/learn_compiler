# Research: sources/bpf-next/include/dt-bindings/reset/axg-aoclkc.h

Source group: `group-003737-d5e6bcefc545`
Grouped report: `Docs/researches/groups/group-003737-d5e6bcefc545_research.md`

## `sources/bpf-next/include/dt-bindings/reset/axg-aoclkc.h`
Purpose: AXG always-on clock/reset block reset IDs. Important symbols: remote, I2C master/slave, UART1/2, IR blaster resets. Dependencies: none. Integration: DTS uses these IDs with the AO clock/reset provider. Risks/study: small AO-local namespace distinct from the main AXG reset controller.
