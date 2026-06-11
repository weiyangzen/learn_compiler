# Research: sources/bpf-next/drivers/net/ipa/ipa_smp2p.c

Source group: `group-002685-3c7c12c5eebb`
Grouped report: `Docs/researches/groups/group-002685-3c7c12c5eebb_research.md`

## `sources/bpf-next/drivers/net/ipa/ipa_smp2p.c`
- Handles modem/AP SMP2P coordination for two things: modem-triggered “GSI setup ready” notification and modem queries about whether IPA power is currently on.
- Important symbols: `struct ipa_smp2p` stores SMEM state handles/bits, IRQ numbers, notification state, and a panic notifier; `ipa_smp2p_notify()` publishes power validity/enabled bits and may take a PM-runtime reference; `ipa_smp2p_modem_setup_ready_isr()` runs `ipa_setup()` when the modem was chosen as firmware/GSI loader.
- Risks/study notes: power-query notification intentionally retains a PM-runtime reference until `ipa_smp2p_notify_reset()` or exit; setup IRQ disable uses a mutex to serialize with shutdown, but normal setup ISR itself does not take that mutex, so the interlock is only partial by design.
