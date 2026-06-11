# Research: sources/bpf-next/drivers/net/ipa/ipa_smp2p.h

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_smp2p.h`
- Public SMP2P lifecycle/control interface used by probe/remove and modem crash paths.
- Important symbols: init/exit, setup-IRQ disable, and notification-state reset.
- Study notes: semantics are narrow and modem-specific; all protocol details live in `ipa_smp2p.c`.
