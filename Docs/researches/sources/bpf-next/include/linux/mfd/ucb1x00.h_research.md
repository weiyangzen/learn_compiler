# Research: sources/bpf-next/include/linux/mfd/ucb1x00.h

Source group: `group-003781-a9985030d8a6`
Grouped report: `Docs/researches/groups/group-003781-a9985030d8a6_research.md`

## `sources/bpf-next/include/linux/mfd/ucb1x00.h`
- Purpose: core header for UCB1200/UCB1300-style mixed-signal companion chips with GPIO, ADC, touchscreen, and audio/telecom control.
- Important symbols: register indices, IO and IRQ bitfields, ADC control/data fields, `struct ucb1x00`, `struct ucb1x00_dev`, `struct ucb1x00_driver`, inline MCP-backed register helpers, and exported IO/ADC APIs.
- Dependencies/integration: tightly coupled to the MCP bus abstraction and Linux GPIO framework; also exposes an internal child-driver bus model.
- Risks: comments note that SIB clocking must be enabled before register access, but that precondition is only documentary; IO and IRQ state are shared across multiple locks and cached fields.
- Study notes: the dual personality matters here: one parent device state object and a small registration API for functional subdrivers.
