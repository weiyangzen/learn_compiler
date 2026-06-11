# Research: sources/bpf-next/drivers/input/misc/cpcap-pwrbutton.c

Source group: `group-002021-d5c2f716edfe`
Grouped report: `Docs/researches/groups/group-002021-d5c2f716edfe_research.md`

## `sources/bpf-next/drivers/input/misc/cpcap-pwrbutton.c`
- Purpose: Motorola CPCAP power-button platform driver.
- Important symbols: `struct cpcap_power_button`, IRQ handler `powerbutton_irq()`, `cpcap_sense_virq()` usage, and DT compatible `"motorola,cpcap-pwrbutton"`.
- Dependencies: CPCAP MFD regmap helpers, platform IRQ, input core.
- Integration role: reports `KEY_POWER` based on the sensed virtual IRQ level and marks the device as wake-capable.
- Risks: very small wrapper; error handling is limited to logging failed IRQ-state reads.
- Study notes: actual pressed/released level comes from `cpcap_sense_virq()`, not from edge semantics alone.
