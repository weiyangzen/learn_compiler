# Research: sources/bpf-next/drivers/net/ipa/ipa_interrupt.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_interrupt.h`
- Interface for IPA interrupt setup/control used by endpoint, power-management, and main driver code.
- Important symbols: per-endpoint suspend interrupt control, simulated suspend interrupt for aggregation workaround, global IPA interrupt type enable/disable, and init/config/deconfig entry points.
- Study notes: comments clarify the perspective mismatch in `TX_SUSPEND` naming: it arrives on AP RX endpoints even though hardware names it from IPA’s perspective.
