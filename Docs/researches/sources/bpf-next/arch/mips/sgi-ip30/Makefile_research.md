# Research: sources/bpf-next/arch/mips/sgi-ip30/Makefile

Source group: `group-000797-d915b358bea5`
Grouped report: `Docs/researches/groups/group-000797-d915b358bea5_research.md`

## `sources/bpf-next/arch/mips/sgi-ip30/Makefile`
- Purpose: build manifest for SGI IP30 support.
- Key symbols/configuration: always builds IRQ/power/setup/timer/xtalk; console and SMP are config-gated.
- Dependencies/integration: reveals that IP30 timing and interrupt handling are HEART-based, while Crosstalk enumeration is separate.
- Risks/study notes: none beyond object selection.
